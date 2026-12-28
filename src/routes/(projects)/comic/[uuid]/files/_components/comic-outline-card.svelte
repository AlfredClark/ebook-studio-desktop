<script lang="ts">
  // 识别结果卡（哑组件）：统计置顶 + 话页树中层独占滚动；
  // 分话按话折叠（默认收起），平铺超 100 页按序号分段折叠，
  // 大话内再按 100 页分组展示，页按钮点选后由步骤页加载预览。
  import * as Accordion from "#components/shadcn-svelte/accordion";
  import FolderOpenIcon from "@lucide/svelte/icons/folder-open";
  import { Button } from "#components/shadcn-svelte/button";
  import type { ComicOutline, ComicPageOutline } from "#libs/commands/types";
  import { m } from "#libs/i18n/paraglide/messages";
  import { formatBytes, formatPaddedPageRange, pageFileName } from "./comic-files";

  /** 未分话时的分组大小：超限按序号分段折叠；大话内同口径分组。 */
  const PAGE_GROUP_SIZE = 100;

  let {
    outline,
    selectedPath = null,
    openingDir = false,
    onSelect,
    onOpenDir,
  }: {
    outline: ComicOutline;
    selectedPath?: string | null;
    /** 打开解析目录进行中：按钮禁用态。 */
    openingDir?: boolean;
    onSelect: (path: string) => void;
    /** 打开解析目录：调系统文件管理器定位项目根（`content.json` 所在），失败 toast 由父组件把守。 */
    onOpenDir: () => void;
  } = $props();

  /** 是否按话折叠：多话，或单话有标题时折叠；单个无标题话按分组规则处理。 */
  const grouped = $derived(outline.volumes.length > 1 || outline.volumes[0]?.title != null);

  /** 未分话时的序号分组：仅一组时不折叠。 */
  const flatGroups = $derived(
    !grouped && outline.volumes.length === 1
      ? chunk(outline.volumes[0].pages, PAGE_GROUP_SIZE)
      : [],
  );
  const flatGrouped = $derived(flatGroups.length > 1);

  /** 数组按固定大小分块。 */
  function chunk<T>(items: T[], size: number): T[][] {
    const groups: T[][] = [];
    for (let i = 0; i < items.length; i += size) {
      groups.push(items.slice(i, i + size));
    }
    return groups;
  }

  /** 话内分组：大话按 100 页分段展示组头，避免一次性渲染上千按钮。 */
  function volumeGroups(pages: ComicPageOutline[]): ComicPageOutline[][] {
    return chunk(pages, PAGE_GROUP_SIZE);
  }

  /** 话内序号基址：分组头按话内序号展示范围。 */
  function groupRange(
    volume: { pages: ComicPageOutline[] },
    groupIndex: number,
    group: ComicPageOutline[],
  ): string {
    const start = groupIndex * PAGE_GROUP_SIZE + 1;
    const range = formatPaddedPageRange(start, start + group.length - 1, volume.pages.length);
    return m.comic_files_outline_page_range({ start: range.start, end: range.end });
  }
</script>

<section aria-label={m.files_parse_result_title()} class="flex h-full min-h-0 flex-col">
  <div class="flex shrink-0 items-center justify-between gap-2">
    <h2 class="min-w-0 flex-1 truncate text-sm font-semibold">{m.files_parse_result_title()}</h2>
    <Button
      variant="ghost"
      size="icon-sm"
      class="shrink-0"
      aria-label={m.comic_files_open_content_dir()}
      title={m.comic_files_open_content_dir()}
      disabled={openingDir}
      onclick={onOpenDir}
    >
      <FolderOpenIcon />
    </Button>
  </div>
  <div class="flex shrink-0 flex-col divide-y divide-border border-b border-border">
    <div class="grid grid-cols-2 gap-x-4 py-3">
      <div class="flex items-baseline justify-between gap-2">
        <p class="text-sm font-medium">{m.comic_files_source_episodes()}</p>
        <p class="text-sm tabular-nums">{outline.volume_count}</p>
      </div>
      <div class="flex items-baseline justify-between gap-2">
        <p class="text-sm font-medium">{m.comic_files_source_pages()}</p>
        <p class="text-sm tabular-nums">{outline.page_count}</p>
      </div>
      <div class="flex items-baseline justify-between gap-2">
        <p class="text-sm font-medium">{m.comic_files_source_size()}</p>
        <p class="text-sm tabular-nums">{formatBytes(outline.total_bytes)}</p>
      </div>
      <div class="flex items-baseline justify-between gap-2">
        <p class="text-sm font-medium">{m.comic_files_outline_invalid()}</p>
        <p class="text-sm tabular-nums">{outline.ignored_count}</p>
      </div>
    </div>
  </div>
  <div class="min-h-0 flex-1 overflow-y-auto">
    {#if grouped}
      <Accordion.Root type="single" class="w-full">
        {#each outline.volumes as volume, i (i)}
          <Accordion.Item
            value={`volume-${i}`}
            class="[&>[data-heading-level]]:sticky [&>[data-heading-level]]:top-0 [&>[data-heading-level]]:z-10 [&>[data-heading-level]]:bg-background"
          >
            <Accordion.Trigger>
              <span class="min-w-0 flex-1 truncate text-left text-sm font-medium">
                {volume.title ?? m.comic_untitled_episode()}
              </span>
              <span class="mr-2 shrink-0 text-sm font-normal text-muted-foreground tabular-nums">
                {m.comic_files_outline_episode_pages({ count: volume.pages.length })}
              </span>
            </Accordion.Trigger>
            <Accordion.Content>
              <div class="flex flex-col gap-3">
                {#each volumeGroups(volume.pages) as group, g (g)}
                  {#if volume.pages.length > PAGE_GROUP_SIZE}
                    <p class="text-xs font-medium text-muted-foreground">
                      {groupRange(volume, g, group)}
                    </p>
                  {/if}
                  <div class="flex flex-col gap-0.5">
                    {#each group as page (page.path)}
                      <button
                        type="button"
                        aria-current={selectedPath === page.path ? "true" : undefined}
                        onclick={() => onSelect(page.path)}
                        class={[
                          "flex items-baseline justify-between gap-2 rounded-sm px-1 py-0.5 text-left text-sm hover:bg-accent",
                          selectedPath === page.path && "bg-accent",
                        ]}
                      >
                        <span class="min-w-0 flex-1 truncate break-words text-muted-foreground">
                          {pageFileName(page.path)}
                        </span>
                        <span class="shrink-0 text-xs text-muted-foreground tabular-nums">
                          {formatBytes(page.size_bytes)}
                        </span>
                      </button>
                    {/each}
                  </div>
                {/each}
              </div>
            </Accordion.Content>
          </Accordion.Item>
        {/each}
      </Accordion.Root>
    {:else if flatGrouped}
      <Accordion.Root type="single" class="w-full">
        {#each flatGroups as group, g (g)}
          {const start = $derived(g * PAGE_GROUP_SIZE + 1)}
          {const end = $derived(start + group.length - 1)}
          {const range = $derived(formatPaddedPageRange(start, end, outline.page_count))}
          <Accordion.Item
            value={`pages-${g}`}
            class="[&>[data-heading-level]]:sticky [&>[data-heading-level]]:top-0 [&>[data-heading-level]]:z-10 [&>[data-heading-level]]:bg-background"
          >
            <Accordion.Trigger>
              <span class="min-w-0 flex-1 truncate text-left text-sm font-medium">
                {m.comic_files_outline_page_range({ start: range.start, end: range.end })}
              </span>
              <span class="mr-2 shrink-0 text-sm font-normal text-muted-foreground tabular-nums">
                {m.comic_files_outline_episode_pages({ count: group.length })}
              </span>
            </Accordion.Trigger>
            <Accordion.Content>
              <div class="flex flex-col gap-0.5">
                {#each group as page (page.path)}
                  <button
                    type="button"
                    aria-current={selectedPath === page.path ? "true" : undefined}
                    onclick={() => onSelect(page.path)}
                    class={[
                      "flex items-baseline justify-between gap-2 rounded-sm px-1 py-0.5 text-left text-sm hover:bg-accent",
                      selectedPath === page.path && "bg-accent",
                    ]}
                  >
                    <span class="min-w-0 flex-1 truncate break-words text-muted-foreground">
                      {pageFileName(page.path)}
                    </span>
                    <span class="shrink-0 text-xs text-muted-foreground tabular-nums">
                      {formatBytes(page.size_bytes)}
                    </span>
                  </button>
                {/each}
              </div>
            </Accordion.Content>
          </Accordion.Item>
        {/each}
      </Accordion.Root>
    {:else}
      {#each outline.volumes as volume, i (i)}
        <div class="flex flex-col gap-1 py-3">
          <p class="text-sm font-medium">{volume.title ?? m.comic_untitled_episode()}</p>
          <div class="flex flex-col gap-0.5">
            {#each volume.pages as page (page.path)}
              <button
                type="button"
                aria-current={selectedPath === page.path ? "true" : undefined}
                onclick={() => onSelect(page.path)}
                class={[
                  "flex items-baseline justify-between gap-2 rounded-sm px-1 py-0.5 text-left text-sm hover:bg-accent",
                  selectedPath === page.path && "bg-accent",
                ]}
              >
                <span class="min-w-0 flex-1 truncate break-words text-muted-foreground">
                  {pageFileName(page.path)}
                </span>
                <span class="shrink-0 text-xs text-muted-foreground tabular-nums">
                  {formatBytes(page.size_bytes)}
                </span>
              </button>
            {/each}
          </div>
        </div>
      {/each}
    {/if}
  </div>
</section>
