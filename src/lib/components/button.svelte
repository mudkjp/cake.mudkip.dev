<script lang="ts">
    import type { Snippet } from "svelte";

    interface Props {
        href: string;
        variant?: "primary" | "secondary";
        children: Snippet;
    }

    let { href, variant = "primary", children }: Props = $props();

    const styles = {
        primary: "bg-white text-black hover:bg-neutral-200",
        secondary: "border border-white/15 bg-[#111] hover:border-white/30 hover:bg-neutral-900"
    };
</script>

<a
    {href}
    class="inline-flex h-10 items-center justify-center gap-2 rounded-lg px-5 text-sm font-semibold transition select-none motion-safe:hover:-translate-y-0.5 motion-safe:active:translate-y-0 sm:h-11 sm:px-6 sm:text-[0.9375rem] {styles[variant]}"
>
    {@render children()}
</a>
