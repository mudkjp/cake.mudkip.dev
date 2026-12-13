<script lang="ts">
    let { iconSize = "1.0625em" }: { iconSize?: string } = $props();
</script>

<span class="inline-flex items-center gap-2 whitespace-nowrap">
    <img
        src="/cake.png"
        alt=""
        draggable="false"
        class="[image-rendering:pixelated]"
        style:width={iconSize}
        style:height={iconSize}
    />
    Cake Client
</span>
