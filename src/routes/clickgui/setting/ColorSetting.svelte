<script lang="ts">
    import "@simonwep/pickr/dist/themes/classic.min.css";
    import "./pickr.scss";
    import {createEventDispatcher, onDestroy, tick} from "svelte";
    import type {ColorSetting as TColorSetting, ModuleSetting} from "../../../integration/types.js";
    import Pickr from "@simonwep/pickr";
    import {convertToSpacedString, spaceSeperatedNames} from "../../../theme/theme_config";
    import {intToRgba, rgbaToHex, rgbaToInt} from "../../../integration/util";
    import {escapeLayer} from "../../../integration/escape";

    export let setting: ModuleSetting;

    const cSetting = setting as TColorSetting;
    const dispatch = createEventDispatcher();

    let colorPicker: HTMLButtonElement;
    let pickr: Pickr | undefined;
    let pickerCreation: Promise<void> | undefined;
    let hidden = true;
    let hex = rgbaToHex(intToRgba(cSetting.value));

    const layer = escapeLayer(() => hidden = true);
    $: layer.setOpen(!hidden);

    function ensurePicker(): Promise<void> {
        if (pickr) return Promise.resolve();
        if (pickerCreation) return pickerCreation;

        pickerCreation = tick().then(() => {
            if (pickr) return;

            pickr = Pickr.create({
                el: colorPicker,
                theme: "classic",
                showAlways: true,
                inline: true,
                default: rgbaToHex(intToRgba(cSetting.value)),
                components: {
                    preview: false,
                    opacity: true,
                    hue: true,
                    interaction: {
                        hex: false,
                        rgba: false,
                        hsla: false,
                        hsva: false,
                        cmyk: false,
                        input: false,
                        clear: false,
                        save: false,
                    },
                },
            });

            pickr.on("change", (value: any) => {
                hex = value.toHEXA().toString();
                const [r, g, b, a] = value.toRGBA();
                cSetting.value = rgbaToInt([r, g, b, a * 255]);
                setting = {...cSetting};
                dispatch("change");
            });
        });

        return pickerCreation;
    }

    async function togglePicker() {
        hidden = !hidden;

        if (!hidden) {
            await ensurePicker();
            pickr?.setColor(hex);
        }
    }

    async function handleValueInput() {
        await ensurePicker();
        pickr?.setColor(hex);
    }

    onDestroy(() => {
        pickr?.destroyAndRemove();
        pickr = undefined;
    });
</script>

<div class="setting">
    <div class="name">{$spaceSeperatedNames ? convertToSpacedString(cSetting.name) : cSetting.name}</div>
    <div class="value-spot">
        <input
            class="value"
            bind:value={hex}
            on:input={handleValueInput}
        />
        <!-- svelte-ignore a11y_consider_explicit_label -->
        <button
            class="color-pickr-button"
            type="button"
            on:click={togglePicker}
            aria-label="Open colour picker"
            style="background-color: {hex};"
        ></button>
    </div>
    <div class="color-picker" class:hidden>
        <button bind:this={colorPicker} type="button" aria-label="Colour picker surface"></button>
    </div>
</div>

<style lang="scss">
    .setting {
        display: grid;
        grid-template-areas:
            "a b"
            "c c";
        padding: 7px 0;
    }

    .name {
        grid-area: a;
        font-weight: 500;
        color: var(--clickgui-text-color);
        font-size: 12px;
    }

    .hidden {
        height: 0;
        display: none;
    }

    .value {
        font-weight: 500;
        color: var(--clickgui-text-color);
        text-align: right;
        font-size: 12px;
        cursor: text;
        text-transform: uppercase;
        background-color: transparent;
        border: none;
        padding: 0;
        margin: 0 15px 0 auto;
        width: 70px;
        font-family: monospace;
    }

    .value-spot {
        grid-area: b;
        display: flex;
        align-items: stretch;
    }

    .color-picker {
        grid-area: c;
    }

    .color-pickr-button {
        margin: -2px 0;
        width: 30px;
        border: 0;
        border-radius: 2px;
        cursor: pointer;
    }

    .color-pickr-button:focus-visible {
        outline: 1px solid #ffffff;
    }
</style>
