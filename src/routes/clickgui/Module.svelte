<script lang="ts">
    import {onDestroy, onMount, tick} from "svelte";
    import {
        getModuleSettings,
        setModuleSettings,
        setModuleEnabled,
    } from "../../integration/rest";
    import type {ConfigurableSetting, InputBind} from "../../integration/types";
    import GenericSetting from "./setting/common/GenericSetting.svelte";
    import {description as descriptionStore, highlightModuleName} from "./clickgui_store";
    import {setItem} from "../../integration/persistent_storage";
    import {convertToSpacedString, spaceSeperatedNames} from "../../theme/theme_config";
    import {scaleFactor} from "./clickgui_store";
    import {UNKNOWN_KEY} from "../../util/utils";

    export let name: string;
    export let enabled: boolean;
    export let description: string;
    export let aliases: string[];
    export let keyBind: InputBind;

    let moduleNameElement: HTMLElement;
    let configurable: ConfigurableSetting;
    let bindValue: InputBind | undefined;
    const path = `clickgui.${name}`;
    let expanded = false;
    let settingsLoaded = false;
    let settingsLoading = false;

    onMount(async () => {
        expanded = localStorage.getItem(path) === "true";
        if (expanded) {
            await loadModuleSettings();
        }
    });

    const unsubscribeHighlight = highlightModuleName.subscribe((m) => {
        if (name !== m) return;

        setTimeout(() => {
            if (!moduleNameElement) return;
            moduleNameElement.scrollIntoView({behavior: "auto", block: "center"});
        }, 150);
    });

    onDestroy(unsubscribeHighlight);

    async function loadModuleSettings() {
        if (settingsLoaded || settingsLoading) return;

        settingsLoading = true;
        try {
            configurable = await getModuleSettings(name);

            const bindSetting = configurable.value.find(setting => setting.valueType === "BIND");
            if (bindSetting) {
                bindValue = bindSetting.value as InputBind;
            } else {
                bindValue = keyBind;
            }

            settingsLoaded = true;
        } finally {
            settingsLoading = false;
        }
    }

    async function updateModuleSettings() {
        if (!configurable) return;

        await setModuleSettings(name, configurable);
        settingsLoaded = false;
        await loadModuleSettings();
    }

    async function toggleModule() {
        await setModuleEnabled(name, !enabled);
    }

    function formatBind() {
        const bind = bindValue ?? keyBind;
        if (!bind || bind.boundKey === UNKNOWN_KEY) return " ";

        const modifiers = (bind.modifiers ?? []).map(modifier => {
            switch (modifier) {
                case "Control": return "CTRL";
                case "Shift": return "SHIFT";
                case "Alt": return "ALT";
                case "Super": return "WIN";
                default: return modifier.toUpperCase();
            }
        });

        const key = bind.boundKey.split(".").pop()?.replaceAll("_", " ").toUpperCase();
        if (key) modifiers.push(key);
        return modifiers.join("+") || " ";
    }

    async function focusBindSetting(e: MouseEvent) {
        e.stopPropagation();
        expanded = true;
        await setItem(path, "true");

        if (!settingsLoaded) {
            await loadModuleSettings();
        }

        await tick();
        const bindRow = moduleNameElement?.parentElement?.querySelector<HTMLElement>('[data-setting-name="Bind"]');
        bindRow?.scrollIntoView({behavior: "auto", block: "nearest"});
        bindRow?.querySelector<HTMLButtonElement>(".change-bind")?.click();
    }

    function setDescription() {
        if (!moduleNameElement) return;

        const boundingRect = moduleNameElement.getBoundingClientRect();
        const y = (boundingRect.top + (moduleNameElement.clientHeight / 2)) * (2 / $scaleFactor);

        let moduleDescription = description;
        if (aliases.length > 0) {
            moduleDescription += ` (aka ${aliases.map(alias => $spaceSeperatedNames ? convertToSpacedString(alias) : alias).join(", ")})`;
        }

        if (window.innerWidth - boundingRect.right > 300) {
            const x = boundingRect.right * (2 / $scaleFactor);
            descriptionStore.set({x, y, anchor: "right", description: moduleDescription});
        } else {
            const x = boundingRect.left * (2 / $scaleFactor);
            descriptionStore.set({x, y, anchor: "left", description: moduleDescription});
        }
    }

    async function toggleExpanded(e: MouseEvent) {
        e.stopPropagation();
        expanded = !expanded;
        await setItem(path, expanded.toString());

        if (expanded && !settingsLoaded) {
            await loadModuleSettings();
        }
    }
</script>

<!-- svelte-ignore a11y-no-static-element-interactions -->
<div class="module" class:expanded>
    <!-- svelte-ignore a11y-click-events-have-key-events -->
    <div
        class="name"
        on:contextmenu|preventDefault={toggleExpanded}
        on:click={toggleModule}
        on:mouseenter={setDescription}
        on:mouseleave={() => descriptionStore.set(null)}
        bind:this={moduleNameElement}
        class:enabled
        class:highlight={name === $highlightModuleName}
    >
        <span class="module-label">{$spaceSeperatedNames ? convertToSpacedString(name) : name}</span>
        <span class="module-actions">
            <button
                class="bind-key"
                type="button"
                title="Click to change keybind"
                on:click={focusBindSetting}
            >[{formatBind()}]</button>
            <button
                class="expand-arrow"
                type="button"
                aria-label="Open module settings"
                aria-expanded={expanded}
                title="Settings"
                on:click={toggleExpanded}
            >⋮</button>
        </span>
    </div>

    {#if expanded}
        <div class="settings">
            {#if settingsLoading}
                <div class="no-settings">Loading settings…</div>
            {:else if configurable && configurable.value.length > 0}
                {#each configurable.value as setting (setting.name)}
                    <GenericSetting {path} bind:setting on:change={updateModuleSettings}/>
                {/each}
            {:else}
                <div class="no-settings">No settings available. Please read the tooltip instead.</div>
            {/if}
        </div>
    {/if}
</div>

<style lang="scss">
  .module {
    position: relative;

    .name {
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      color: var(--clickgui-text-dimmed-color);
      font-size: 12px;
      font-weight: 500;
      position: relative;
      padding: 7px 8px;
      text-align: left;

      &.highlight::before {
        content: "";
        position: absolute;
        inset: 0;
        border: solid 1px var(--clickgui-module-highlight-color);
        pointer-events: none;
      }

      &:hover {
        background-color: var(--clickgui-module-hover-background-color);
        color: var(--clickgui-text-color);
      }

      &.enabled { color: var(--clickgui-module-enabled-color); }
    }

    .module-label {
      min-width: 0;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      pointer-events: none;
    }

    .module-actions {
      display: flex;
      align-items: center;
      gap: 5px;
      margin-left: auto;
      flex: 0 0 auto;
    }

    .bind-key {
      min-width: 20px;
      padding: 1px 4px;
      border: 1px solid var(--clickgui-input-border-color);
      border-radius: 2px;
      background: var(--clickgui-input-background-color);
      color: var(--clickgui-text-dimmed-color);
      font: 500 9px/13px "Inter", sans-serif;
      cursor: pointer;
    }

    .expand-arrow {
      all: unset;
      width: 15px;
      height: 17px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--clickgui-text-dimmed-color);
      font-size: 16px;
      line-height: 12px;
      cursor: pointer;
    }

    .no-settings {
      padding: 7px 2px;
      color: var(--clickgui-text-dimmed-color);
      font-size: 10px;
    }

    .settings {
      padding: 2px 8px 5px;
      background-color: var(--clickgui-module-settings-background-color);
      border-left: solid 2px var(--clickgui-module-settings-border-color);
    }
  }
</style>
