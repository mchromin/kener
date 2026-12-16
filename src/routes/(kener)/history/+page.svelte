<script lang="ts">
  import { resolve } from "$app/paths";
  import { onMount } from "svelte";
  import { t } from "$lib/stores/i18n";
  import { formatDate } from "$lib/stores/datetime";
  import { selectedTimezone } from "$lib/stores/timezone";
  import { getEndOfDayAtTz } from "$lib/client/datetime";
  import Search from "@lucide/svelte/icons/search";
  import CircleQuestionMark from "@lucide/svelte/icons/circle-question-mark";
  import * as Tooltip from "$lib/components/ui/tooltip/index.js";
  import Plus from "@lucide/svelte/icons/plus";
  import X from "@lucide/svelte/icons/x";
  import { calculateMovingAverage, nearestHistoryPoint, uptimeTicks, type UptimePoint } from "$lib/client/history-chart";
  import clientResolver from "$lib/client/resolver.js";
  import type { MonitorBarResponse } from "$lib/server/api-server/monitor-bar/get.js";

  const MAX_SELECTED_MONITORS = 10;
  const rangeOptions = [30, 90, 365, 730];
  const averageOptions = [1, 3, 7, 14, 30];
  const chartColors = ["#16817a", "#e76f51", "#ad7f19", "#55718a", "#a34f69", "#5c8a35", "#7655a3", "#a65d28", "#2878a0", "#b33f62"];

  let { data } = $props();
  let selectedTags = $state<string[]>([]);
  let search = $state("");
  const queryText = $derived(search.trim().toLowerCase());
  const available = $derived(data.monitors.filter(({ name, tag }) =>
    !selectedTags.includes(tag) && `${name} ${tag}`.toLowerCase().includes(queryText)
  ));
  let rangeDays = $state(90);
  let chartWidth = $state(1000);
  let chartHeight = $state(480);
  const plotRight = $derived(chartWidth - 16);
  let averageDays = $state(7);
  let responseData = $state<Record<string, MonitorBarResponse>>({});
  let loading = $state(true);
  let loadError = $state(false);
  let requestController: AbortController | undefined;
  let loadedRange = "";

  const availableAverageOptions = $derived(averageOptions.filter((days) => days <= rangeDays));
  const chartSeries = $derived.by(() =>
    selectedTags.flatMap((tag, index) => {
      const monitor = data.monitors.find((candidate) => candidate.tag === tag);
      const response = responseData[tag];
      if (!monitor || !response) return [];

      const points = calculateMovingAverage(response.uptimeByDay ?? [], averageDays);
      return [{ tag, name: monitor.name, color: chartColors[index % chartColors.length], points }];
    }),
  );
  const ticks = $derived(uptimeTicks(chartSeries));
  const hitSeries = $derived(chartSeries.map(({ tag, points }) => ({
    tag,
    points: points.map(({ uptime }, index) =>
      uptime === null ? null : { x: pointX(index, points.length), y: pointY(uptime) }
    ),
  })));
  let hovered = $state<{ tag: string; index: number } | null>(null);
  function updateHover(event: PointerEvent & { currentTarget: SVGSVGElement }) {
    const bounds = event.currentTarget.getBoundingClientRect();
    const next = nearestHistoryPoint(hitSeries, event.clientX - bounds.left, event.clientY - bounds.top);
    if (next?.tag !== hovered?.tag || next?.index !== hovered?.index) hovered = next;
  }
  const tooltip = $derived.by(() => {
    if (!hovered) return null;
    const { tag, index } = hovered;
    const series = chartSeries.find((item) => item.tag === tag);
    const point = series?.points[index];
    if (!series || point?.uptime == null) return null;
    const x = pointX(index, series.points.length);
    const y = pointY(point.uptime);
    const width = Math.min(220, chartWidth);
    return {
      name: series.name, color: series.color, uptime: point.uptime, ts: point.ts,
      width, left: Math.max(0, Math.min(x - width / 2, chartWidth - width)), y,
    };
  });
  const axisLabels = $derived.by(() => {
    const points = chartSeries[0]?.points ?? [];
    if (points.length < 2) return [];
    const intervals = Math.min(points.length - 1, Math.max(1, Math.floor((plotRight - 46) / 125)));
    return Array.from({ length: intervals + 1 }, (_, position) => {
      const index = Math.round((position * (points.length - 1)) / intervals);
      return {
        index,
        x: pointX(index, points.length),
        label: $formatDate(new Date(points[index].ts * 1000), data.dateAndTimeFormat.dateOnly),
      };
    });
  });

  async function loadChart(tags: string[] = selectedTags, days: number = rangeDays) {
    hovered = null;
    requestController?.abort();
    const endOfDay = getEndOfDayAtTz($selectedTimezone);
    const rangeKey = `${days}:${endOfDay}`;
    if (loadedRange !== rangeKey) {
      loadedRange = rangeKey;
      responseData = {};
    }
    loadError = false;

    const missing = tags.filter((tag) => !Object.hasOwn(responseData, tag));
    if (missing.length === 0) {
      loading = false;
      return;
    }

    const controller = new AbortController();
    requestController = controller;
    const query = new URLSearchParams({
      tags: missing.join(","),
      days: String(days),
      dailyUptime: "1",
      endOfDayTodayAtTz: String(endOfDay),
    });
    loading = true;

    try {
      const response = await fetch(clientResolver(resolve, "/dashboard-apis/monitor-bars") + `?${query}`, {
        signal: controller.signal,
      });
      if (!response.ok) throw new Error("Monitor history request failed");
      const payload = (await response.json()) as { data: Record<string, MonitorBarResponse> };
      if (controller.signal.aborted) return;
      Object.assign(responseData, payload.data);
      loadError = missing.some((tag) => !Object.hasOwn(payload.data, tag));
    } catch {
      if (!controller.signal.aborted) loadError = true;
    } finally {
      if (!controller.signal.aborted) loading = false;
    }
  }

  onMount(() => {
    selectedTags = [...data.defaultTags];
    const unsubscribe = selectedTimezone.subscribe(() => void loadChart());
    return () => {
      unsubscribe();
      requestController?.abort();
    };
  });

  function toggleMonitor(tag: string, checked: boolean) {
    let nextTags = selectedTags;
    if (checked) {
      if (selectedTags.length >= MAX_SELECTED_MONITORS || selectedTags.includes(tag)) return;
      nextTags = [...selectedTags, tag];
    } else {
      nextTags = selectedTags.filter((selectedTag) => selectedTag !== tag);
    }
    selectedTags = nextTags;
    void loadChart(nextTags, rangeDays);
  }

  function changeRange(days: number) {
    rangeDays = days;
    if (averageDays > days) averageDays = days;
    void loadChart(selectedTags, days);
  }

  function clearSelection() {
    selectedTags = [];
    void loadChart([], rangeDays);
  }

  function pointX(index: number, length: number): number {
    return length < 2 ? 46 : (index / (length - 1)) * (plotRight - 46) + 46;
  }

  function pointY(value: number): number {
    return 18 + ((100 - value) / (100 - ticks[0])) * (chartHeight - 62);
  }

  function linePath(points: UptimePoint[]): string {
    let path = "";
    let drawingSegment = false;

    points.forEach((point, index) => {
      if (point.uptime === null) {
        drawingSegment = false;
      } else {
        path += `${drawingSegment ? " L" : " M"}${pointX(index, points.length)} ${pointY(point.uptime)}`;
        drawingSegment = true;
      }
    });

    return path;
  }
</script>

<svelte:head>
  <title>{$t("Uptime history")} - {data.siteName}</title>
</svelte:head>

{#snippet controlLabel(label: string, explanation: string)}
  <span class="inline-flex items-center gap-1">
    {label}
    <Tooltip.Root>
      <Tooltip.Trigger aria-label={label} class="text-muted-foreground hover:text-foreground cursor-help rounded-full">
        <CircleQuestionMark class="size-4" />
      </Tooltip.Trigger>
      <Tooltip.Content class="max-w-64" sideOffset={5}>{explanation}</Tooltip.Content>
    </Tooltip.Root>
  </span>
{/snippet}

<section class="relative left-1/2 flex w-[min(96rem,calc(100vw-3rem))] min-w-full -translate-x-1/2 flex-col gap-6 pb-8">

  <div class="grid gap-5 border-y py-4 sm:grid-cols-2">
    <fieldset>
      <legend class="mb-2 text-sm font-medium">
        {@render controlLabel($t("Range"), $t("The chart shows the last %count days, including today.", { count: String(rangeDays) }))}
      </legend>
      <div class="inline-flex flex-wrap rounded-md border p-1" role="group" aria-label={$t("Range")}>
        {#each rangeOptions as days (days)}
          <button
            type="button"
            class="rounded-sm px-3 py-1.5 text-sm whitespace-nowrap transition-colors {rangeDays === days
              ? 'bg-primary text-primary-foreground'
              : 'text-muted-foreground hover:text-foreground'}"
            aria-pressed={rangeDays === days}
            onclick={() => changeRange(days)}
          >
            {days} {$t(days === 1 ? "day" : "days")}
          </button>
        {/each}
      </div>
    </fieldset>

    <fieldset class="sm:justify-self-end">
      <legend class="mb-2 text-sm font-medium">
        {@render controlLabel(
          $t("Average window"),
          averageDays === 1
            ? $t("Each point shows uptime for that day only.")
            : $t("Each point shows average uptime over the %count days ending on that date.", { count: String(averageDays) })
        )}
      </legend>
      <div class="inline-flex flex-wrap rounded-md border p-1" role="group" aria-label={$t("Average window")}>
        {#each availableAverageOptions as days (days)}
          <button
            type="button"
            class="rounded-sm px-3 py-1.5 text-sm whitespace-nowrap transition-colors {averageDays === days
              ? 'bg-primary text-primary-foreground'
              : 'text-muted-foreground hover:text-foreground'}"
            aria-pressed={averageDays === days}
            onclick={() => (averageDays = days)}
          >
            {days} {$t(days === 1 ? "day" : "days")}
          </button>
        {/each}
      </div>
    </fieldset>
  </div>

  {#if data.monitors.length === 0}
    <p class="text-muted-foreground py-12 text-center">{$t("No monitors available on this status page.")}</p>
  {:else}
    <section aria-label={$t("Daily uptime history")} class="rounded-lg border p-4 sm:p-5">
      <div class="mb-3 flex items-center justify-between gap-3">
        <h1 class="text-base font-medium">{$t("Daily uptime history")}</h1>
        {#if loadError && chartSeries.length > 0}
          <span class="text-destructive text-xs" role="alert">{$t("Unable to load monitor history.")}</span>
        {:else if loading && chartSeries.length === 0}
          <span class="text-muted-foreground text-xs">{$t("Loading history...")}</span>
        {/if}
      </div>

      {#if loadError && chartSeries.length === 0}
        <p class="text-destructive py-14 text-center">{$t("Unable to load monitor history.")}</p>
      {:else if loading && selectedTags.length === 0}
        <p class="text-muted-foreground py-14 text-center">{$t("Loading history...")}</p>
      {:else if selectedTags.length === 0}
        <p class="text-muted-foreground py-14 text-center">{$t("Select at least one monitor to show the chart.")}</p>
      {:else if !loading && !chartSeries.some((series) => series.points.some((point) => point.uptime !== null))}
        <p class="text-muted-foreground py-14 text-center">{$t("No data")}</p>
      {:else}
        <div class="relative h-80 sm:h-[clamp(420px,55vh,640px)]" bind:clientWidth={chartWidth} bind:clientHeight={chartHeight}>
          <svg class="size-full" role="img" aria-label={$t("Daily uptime history")}
            onpointermove={updateHover} onpointerleave={() => (hovered = null)} onpointercancel={() => (hovered = null)}>
            <g aria-hidden="true" pointer-events="none" class="stroke-foreground/10 dark:stroke-foreground/15">
              {#each axisLabels as label, index (label.index)}
                <line x1={label.x} x2={label.x} y1={pointY(100) - 14} y2={pointY(ticks[0]) + 12} />
                {#if index > 0}
                  {@const previous = axisLabels[index - 1]}
                  {@const divisions = Math.min(3, label.index - previous.index)}
                  {#each Array(divisions - 1) as _, offset (offset)}
                    {@const x = previous.x + ((label.x - previous.x) * (offset + 1)) / divisions}
                    <line x1={x} x2={x} y1={pointY(100) - 14} y2={pointY(ticks[0]) + 12} />
                  {/each}
                {/if}
              {/each}
              {#each ticks as tick (tick)}
                <line x1="41" x2={plotRight + 12} y1={pointY(tick)} y2={pointY(tick)} />
              {/each}
            </g>
            {#each ticks as tick (tick)}
              <text x="38" y={pointY(tick) + 4} text-anchor="end" class="fill-muted-foreground text-xs">{tick}%</text>
            {/each}
            {#each chartSeries as series (series.tag)}
              <g class="history-series">
                <path d={linePath(series.points)} fill="none" stroke={series.color} stroke-width={chartSeries.length > 1 ? 1.25 : 1.75} stroke-linecap="round" stroke-linejoin="round" />
                {#each series.points as point, index (`${series.tag}-${point.ts}`)}
                  {#if point.uptime !== null}
                    {@const isolated = series.points[index - 1]?.uptime == null && series.points[index + 1]?.uptime == null}
                    <circle cx={pointX(index, series.points.length)} cy={pointY(point.uptime)} r="2" fill={series.color}
                      role="img" aria-label={`${series.name}: ${point.uptime.toFixed(2)}% · ${$formatDate(new Date(point.ts * 1000), data.dateAndTimeFormat.dateOnly)}`}
                      fill-opacity={isolated || (hovered?.tag === series.tag && hovered.index === index) ? 1 : 0} />
                  {/if}
                {/each}
              </g>
            {/each}
            {#each axisLabels as label (label.index)}
              <text
                x={Math.max(48, Math.min(label.x, chartWidth - 48))}
                y={chartHeight - 12}
                text-anchor="middle"
                class="fill-muted-foreground text-[11px]"
              >
                {label.label}
              </text>
            {/each}
          </svg>
          {#if tooltip}
            <div role="tooltip" class="pointer-events-none absolute z-10 rounded-md border bg-popover px-3 py-2 text-xs text-popover-foreground shadow-md"
              style:width="{tooltip.width}px" style:left="{tooltip.left}px"
              style:top={tooltip.y < chartHeight / 2 ? `${tooltip.y + 12}px` : undefined}
              style:bottom={tooltip.y >= chartHeight / 2 ? `${chartHeight - tooltip.y + 12}px` : undefined}>
              <div class="flex items-center gap-2 font-medium">
                <span class="size-2 shrink-0 rounded-full" style:background-color={tooltip.color}></span>
                <span class="line-clamp-2 wrap-anywhere">{tooltip.name}</span>
              </div>
              <div class="mt-1 flex flex-wrap justify-between gap-1 tabular-nums">
                <span class="text-muted-foreground">{$formatDate(new Date(tooltip.ts * 1000), data.dateAndTimeFormat.dateOnly)}</span>
                <strong>{tooltip.uptime.toFixed(2)}%</strong>
              </div>
            </div>
          {/if}
        </div>
        <ul class="mt-3 flex flex-wrap gap-x-5 gap-y-2 border-t pt-3">
          {#each chartSeries as series (series.tag)}
            <li class="flex min-w-0 items-center gap-2 text-sm">
              <span class="size-2.5 shrink-0 rounded-full" style:background-color={series.color}></span>
              <span class="max-w-56 truncate">{series.name}</span>
            </li>
          {/each}
        </ul>
      {/if}
    </section>

    <div class="grid gap-5 text-sm sm:grid-cols-2">
      <section class="min-w-0" aria-label={$t("Monitors")}>
        <label class="flex h-10 items-center gap-2 rounded-md border px-3 focus-within:ring-2">
          <Search class="text-muted-foreground size-4 shrink-0" />
          <input type="search" class="min-w-0 flex-1 outline-none" bind:value={search}
            placeholder={$t("Search monitors")} aria-label={$t("Search monitors")} />
          <span class="text-muted-foreground tabular-nums">{available.length}</span>
        </label>
        <ul class="mt-2 max-h-64 divide-y overflow-y-auto">
          {#each available as monitor (monitor.tag)}
            <li><button type="button" class="hover:bg-muted flex w-full items-center gap-3 px-3 py-2 text-left disabled:opacity-50"
              disabled={selectedTags.length >= MAX_SELECTED_MONITORS} onclick={() => toggleMonitor(monitor.tag, true)}>
              <span class="min-w-0 flex-1 wrap-anywhere">{monitor.name}<small class="text-muted-foreground block">{monitor.tag}</small></span>
              <Plus class="size-4 shrink-0" />
            </button></li>
          {:else}
            <li class="text-muted-foreground p-3">{$t("No matching monitors")}</li>
          {/each}
        </ul>
      </section>
      <section class="min-w-0" aria-labelledby="history-monitor-selection">
        <div class="flex h-10 items-center justify-between gap-2 border-b">
          <h2 id="history-monitor-selection" aria-live="polite" class="font-medium">{$t("Selected: %count", { count: `${selectedTags.length}/${MAX_SELECTED_MONITORS}` })}</h2>
          <button type="button" class="text-muted-foreground text-xs hover:underline disabled:opacity-50" disabled={!selectedTags.length} onclick={clearSelection}>{$t("Clear selection")}</button>
        </div>
        <ul class="mt-2 max-h-64 divide-y overflow-y-auto">
          {#each selectedTags as tag, index (tag)}
            {@const name = data.monitors.find((monitor) => monitor.tag === tag)?.name ?? tag}
            <li><button type="button" class="hover:bg-muted flex w-full items-center gap-3 px-3 py-2 text-left"
              title={$t("Remove monitor")} aria-label={`${$t("Remove monitor")}: ${name} (${tag})`} onclick={() => toggleMonitor(tag, false)}>
              <span class="size-2.5 shrink-0 rounded-full" style:background-color={chartColors[index]}></span>
              <span class="min-w-0 flex-1 wrap-anywhere">{name}<small class="text-muted-foreground block">{tag}</small></span>
              <X class="size-4 shrink-0" />
            </button></li>
          {/each}
        </ul>
      </section>
    </div>
  {/if}
</section>

<style>
  @media (prefers-reduced-motion: no-preference) {
    .history-series {
      animation: reveal-series 450ms ease-out;
    }

    @keyframes reveal-series {
      from { clip-path: inset(-6px 100% -6px -6px) fill-box; }
      to { clip-path: inset(-6px) fill-box; }
    }
  }
</style>