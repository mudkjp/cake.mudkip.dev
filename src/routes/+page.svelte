<script lang="ts">
    import { ArrowUpRight } from "@lucide/svelte";
    import DotMatrix from "./DotMatrix.svelte";
    import GameWindow from "./GameWindow.svelte";

    const repository = "https://github.com/mudkjp/cake-client";
    const subheading = "The lightweight Minecraft mod your game needs.";
</script>

<svelte:head>
    <meta name="description" content={subheading} />
    <meta property="og:title" content="Cake Client" />
    <meta property="og:description" content={subheading} />
    <meta name="twitter:description" content={subheading} />
</svelte:head>

<div class="relative isolate min-h-svh overflow-clip font-sans">
    <DotMatrix />

    <header class="mx-auto flex h-18 w-[90%] max-w-300 items-center justify-between text-[0.8125rem] sm:h-22 sm:text-[0.9375rem]">
        <a href="/" class="flex items-center gap-2 text-[0.9375rem] font-bold sm:text-lg">
            <img src="/cake.png" width="128" height="128" alt="" class="size-[1.0625em] [image-rendering:pixelated]" />
            Cake Client
        </a>

        <nav aria-label="Main" class="flex items-center gap-3 font-medium text-neutral-400 sm:gap-5">
            <a class="hidden text-white sm:block" aria-current="page" href="#">Overview</a>
            <a class="transition-colors hover:text-white" href="#">Changelog</a>
            <a class="flex items-center gap-1 transition-colors hover:text-white" href="#">
                Support <ArrowUpRight size={16} aria-hidden="true" />
            </a>
        </nav>
    </header>

    <main class="mx-auto flex flex-col items-center px-4 pb-16 text-center sm:px-10 sm:pb-24">
        <h1 class="text-[clamp(2.625rem,12.5vw,4rem)] leading-[1.04] font-bold sm:text-[clamp(4rem,7vw,5.75rem)]">
            Cake Client
        </h1>

        <p class="mt-4 rounded-full bg-black px-3 text-lg font-[450] text-balance text-neutral-300/85 sm:text-xl">
            {subheading}
        </p>

        <div class="mt-7 flex gap-3 sm:mt-8 sm:gap-4">
            <a class="action bg-white text-black hover:bg-neutral-200" href="{repository}/releases">
                <svg aria-hidden="true" width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
                    <path d="M10 2h4a1 1 0 0 1 1 1v6h3a1 1 0 0 1 .7 1.7l-6 6a1 1 0 0 1-1.4 0l-6-6A1 1 0 0 1 6 9h3V3a1 1 0 0 1 1-1ZM3 15a1 1 0 0 1 1 1v3h16v-3a1 1 0 0 1 2 0v4a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-4a1 1 0 0 1 1-1Z" />
                </svg>
                Download
            </a>
            <a class="action border border-white/15 bg-[#111] hover:border-white/30 hover:bg-neutral-900" href={repository}>
                <svg aria-hidden="true" width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
                    <path d="M12 .297a12 12 0 0 0-3.79 23.39c.6.11.82-.26.82-.58v-2.23c-3.34.73-4.04-1.42-4.04-1.42-.55-1.39-1.34-1.76-1.34-1.76-1.09-.75.08-.73.08-.73 1.21.08 1.84 1.24 1.84 1.24 1.07 1.83 2.81 1.3 3.5 1 .11-.78.42-1.3.76-1.6-2.67-.3-5.47-1.33-5.47-5.93 0-1.31.47-2.38 1.24-3.22-.12-.3-.54-1.52.12-3.18 0 0 1-.32 3.3 1.23a11.5 11.5 0 0 1 6 0c2.29-1.55 3.3-1.23 3.3-1.23.66 1.66.24 2.88.12 3.18a4.65 4.65 0 0 1 1.24 3.22c0 4.61-2.81 5.62-5.48 5.92.43.37.81 1.1.81 2.22v3.29c0 .32.22.69.83.57A12 12 0 0 0 12 .297Z" />
                </svg>
                GitHub
            </a>
        </div>

        <GameWindow />
    </main>
</div>

<style>
    main {
        padding-top: clamp(3.25rem, 8svh, 6rem);
    }

    @media (width < 40rem) {
        main {
            padding-top: clamp(3rem, 12svh, 7.5rem);
        }
    }
</style>
