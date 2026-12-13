<script lang="ts">
    // Quantize the radial falloff into aligned grids, from the smallest dots inward.
    const peak = 1.5;
    const step = 0.125;
    const rings = Array.from({ length: peak / step }, (_, index) => {
        const radius = (index + 1) * step;
        const distance = Math.sqrt((peak - radius + step / 2) / 1.25);
        return { radius, distance };
    });
</script>

<svg aria-hidden="true" class="pointer-events-none absolute inset-0 -z-10 mx-auto size-full max-w-[116rem]">
    <defs>
        {#each rings as { radius }, index}
            <pattern id="dots-{index}" patternUnits="userSpaceOnUse" width="16" height="16" x="-8" y="-8">
                <rect width="16" height="16" fill="black" />
                <circle cx="8" cy="8" r={radius} fill="#383838" />
            </pattern>
        {/each}
    </defs>
    <g style="transform: translate(50%, 45%)">
        {#each rings as { distance }, index}
            <ellipse rx="{50 * distance}%" ry="{46 * distance}%" fill="url(#dots-{index})" />
        {/each}
    </g>
</svg>

<style>
    @media (width >= 75rem) {
        pattern {
            transform: scale(1.125);
        }
    }
</style>
