<script lang="ts">
    import "@simonwep/pickr/dist/themes/classic.min.css";
    import "./pickr.scss";
    import {createEventDispatcher, onDestroy, tick} from "svelte";
    import type {ColorSetting, ModuleSetting,} from "../../../integration/types.js";
    import Pickr from "@simonwep/pickr";
    import {convertToSpacedString, spaceSeperatedNames} from "../../../theme/theme_config";
    import {intToRgba, rgbaToHex, rgbaToInt} from "../../../integration/util";
    import {escapeLayer} from "../../../integration/escape";

    export let setting: ModuleSetting;

    const cSetting = setting as ColorSetting;

    const dispatch = createEventDispatcher();

    let colorPicker: HTMLElement;
    let pickr: Pickr | undefined;
    let pickerCreation: Promise<void> | undefined;
    let hidden = true;

    let hex = rgbaToHex(intToRgba(cSetting.value));

    const layer = escapeLayer(() => hidden = true);
    $: layer.setOpen(!hidden);

    function ensurePicker() {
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

            pickr.on("change", (v: any) => {
                hex = v.toHEXA().toString();
                const [r, g, b, a] = v.toRGBA();
                cSetting.value = rgbaToInt([r, g, b, a * 255]);
                setting = { ...cSetting };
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

    onDestroy(() => {
        pickr?.destroyAndRemove();
        pickr = undefined;
    });

