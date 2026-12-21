<script>
	import SoonBadge from "#lib/SoonBadge.svelte";
	import AndroidIcon from "./AndroidIcon.svelte";
	import IosIcon from "./IosIcon.svelte";
	import img07 from "./07.avif";
</script>

<div class="flex w-full max-w-3xl justify-center sm:justify-between">
	<div class="flex flex-col gap-2 text-sm xxs:gap-4 xxs:text-base">
		<a
			href="https://git.valegram.org/valegram/valegram-android/releases/latest"
			class="link"
		>
			<AndroidIcon />
			<span>Download for <span class="font-semibold">Android</span></span>
		</a>
		<span class="link disabled">
			<IosIcon />
			<span>
				Download for <span class="font-semibold">iPhone / iPad</span>
			</span>
			<SoonBadge />
		</span>
		<span class="link disabled">
			<span>
				Download for <span class="font-semibold">PC / Linux</span>
			</span>
			<SoonBadge />
		</span>
		<span class="link disabled">
			<span>
				Download for <span class="font-semibold">macOS</span>
			</span>
			<SoonBadge />
		</span>
		<a
			href="https://git.valegram.org/valegram/"
			class="link"
		>
			View source code
		</a>
	</div>
	<img src={img07} alt="" width="200" height="200" class="max-sm:hidden" />
</div>

<style lang="postcss">
	@reference "../layout.css";

	.link {
		@apply flex h-6.75 w-fit flex-row items-center gap-2.5;

		& > :global(svg) {
			@apply w-5.5 shrink-0;
		}

		&:not(:has(> :global(svg))) {
			@apply pl-8;
		}

		&:not(.disabled) :global(svg) {
			@apply text-[#1086D7];
		}
	}
</style>
