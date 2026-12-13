<script lang="ts">
    import { Icon, type IconSource } from "@xylightdev/svelte-hero-icons";
    import type { Snippet } from "svelte";

    interface Props {
        href: string;
        class?: string;
        current?: boolean;
        icon?: IconSource;
        children: Snippet;
    }

    let { href, class: className, current = false, icon, children }: Props = $props();
</script>

<a
    {href}
    aria-current={current ? "page" : undefined}
    class={["flex items-center gap-1 transition-colors hover:text-white aria-[current=page]:text-white", className]}
>
    {@render children()}
    {#if icon}
        <Icon src={icon} size={16} mini />
    {/if}
</a>
