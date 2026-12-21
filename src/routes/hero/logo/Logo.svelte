<script>
	import TelegramLogo from "./TelegramLogo.svelte";
	import ValegramWordmark from "./ValegramWordmark.svelte";
</script>

<div class="flex flex-col items-center justify-center">
	<div class="flex flex-col items-center gap-4.5">
		<TelegramLogo />
		<div class="flex flex-col items-center gap-1.5 text-center">
			<ValegramWordmark />
			<p
				class="text-center font-sans text-lg leading-snug font-normal text-muted"
			>
				bullshit-free Telegram fork
			</p>
		</div>
	</div>
</div>
