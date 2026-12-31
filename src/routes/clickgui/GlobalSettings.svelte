<script lang="ts">
    import {onMount} from "svelte";
    import type {ConfigurableSetting} from "../../integration/types";
    import {getGlobalSettings, setGlobalSettings} from "../../integration/rest";
    import GenericSetting from "./setting/common/GenericSetting.svelte";

    let globalSettings = $state<ConfigurableSetting | null>(null);
    let rainbowEnabled = $state(false);
    let rainbowSpeed = $state(12);

    async function fetchGlobalSettings() {
        globalSettings = await getGlobalSettings();
    }

    async function updateGlobalSettings() {
        if (!globalSettings) return;

        await setGlobalSettings($state.snapshot(globalSettings));
        await fetchGlobalSettings();
    }

    function applyRainbowSettings() {
        const safeSpeed = Math.max(3, Math.min(30, Number(rainbowSpeed) || 12));
        rainbowSpeed = safeSpeed;

        try {
            localStorage.setItem("simplisticbounce.rainbow.enabled", String(rainbowEnabled));
            localStorage.setItem("simplisticbounce.rainbow.speed", String(safeSpeed));
        } catch {
            // The GUI still works when browser storage is unavailable.
        }

        const clickGui = document.querySelector<HTMLElement>(".clickgui");
        if (!clickGui) return;

        clickGui.classList.toggle("rainbow-mode", rainbowEnabled);
        clickGui.style.setProperty("--vape-rainbow-duration", `${safeSpeed}s`);
    }

    onMount(() => {
        fetchGlobalSettings();

        try {
            rainbowEnabled = localStorage.getItem("simplisticbounce.rainbow.enabled") === "true";
            const storedSpeed = Number(localStorage.getItem("simplisticbounce.rainbow.speed"));
            if (Number.isFinite(storedSpeed) && storedSpeed >= 3 && storedSpeed <= 30) {
                rainbowSpeed = storedSpeed;
            }
        } catch {
            // Keep the static accent defaults.
        }

        applyRainbowSettings();
    });
</script>

<div class="vape-global-settings">
    <label class="rainbow-toggle">
        <input type="checkbox" bind:checked={rainbowEnabled} onchange={applyRainbowSettings}/>
        <span>Rainbow accent</span>
    </label>
    <label class="rainbow-speed" class:disabled={!rainbowEnabled}>
        <span>Cycle time</span>
        <input type="range" min="3" max="30" step="1" bind:value={rainbowSpeed} disabled={!rainbowEnabled} oninput={applyRainbowSettings}/>
        <span>{rainbowSpeed}s</span>
    </label>
</div>

{#if globalSettings}
    <div class="settings">
        {#each globalSettings.value as _, i (globalSettings.value[i].name)}
            <GenericSetting
                    path="clickgui.settings"
                    bind:setting={globalSettings.value[i]}
                    on:change={updateGlobalSettings}
            />
        {/each}
    </div>
{/if}

<style lang="scss">
  .settings {
    background-color: var(--clickgui-module-settings-background-color);
    padding: 0 11px;
  }
</style>
