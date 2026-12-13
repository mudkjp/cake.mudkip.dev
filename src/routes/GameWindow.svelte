<script lang="ts">
    import { ArrowsPointingOut, Icon, Minus, XMark } from "@xylightdev/svelte-hero-icons";
    import Brand from "#lib/components/Brand.svelte";

    let lit = $state(false);
    let x = $state(0.5);
    let y = $state(0.5);

    function track(event: PointerEvent & { currentTarget: HTMLDivElement }) {
        const bounds = event.currentTarget.getBoundingClientRect();
        x = (event.clientX - bounds.left) / bounds.width;
        y = (event.clientY - bounds.top) / bounds.height;
        lit = true;
    }

    function reset() {
        lit = false;
    }
</script>

<div
    class="mt-[clamp(3rem,6.5svh,5rem)] w-full max-w-250 select-none perspective-[1600px]"
    role="presentation"
    class:lit
    style:--x={`${x * 100}%`}
    style:--y={`${y * 100}%`}
    style:--pitch={`${(0.5 - y) * 10}deg`}
    style:--yaw={`${(x - 0.5) * 9}deg`}
    onpointermove={track}
    onpointerdown={track}
    onpointerleave={reset}
    onpointercancel={reset}
>
    <figure class="pointer-events-none relative overflow-hidden rounded-xl bg-neutral-900 ring-1 ring-white/15">
        <figcaption class="flex h-8 items-center gap-2 px-3 text-xs font-medium text-neutral-200 sm:h-10 sm:px-4 sm:text-[0.8125rem]">
            <Brand iconSize="16px" />
            <span aria-hidden="true" class="ml-auto flex items-center gap-5 text-neutral-400 sm:gap-7">
                <Icon src={Minus} size={14} mini />
                <Icon src={ArrowsPointingOut} size={11} mini />
                <Icon src={XMark} size={15} mini />
            </span>
        </figcaption>
        <img
            src="/cake-client.webp"
            width="2560"
            height="1371"
            class="w-full"
            draggable="false"
            alt="Minecraft Java Edition main menu with a dirt background and the Mods button"
            fetchpriority="high"
        />
    </figure>
</div>

<style>
    figure::after {
        content: "";
        position: absolute;
        inset: 0;
        background: radial-gradient(ellipse 41% 57% at var(--x) var(--y), #ffffff1b, transparent);
        opacity: 0;
        transition: opacity 300ms ease;
    }

    .lit figure::after {
        opacity: 1;
    }

    @media (prefers-reduced-motion: no-preference) {
        figure {
            transition: transform 450ms ease-out;
        }

        .lit figure {
            transform: rotateX(var(--pitch)) rotateY(var(--yaw));
            transition-duration: 160ms;
        }
    }
</style>
