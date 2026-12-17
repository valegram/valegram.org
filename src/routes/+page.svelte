<script>
	import Hero from "./hero/Hero.svelte";
	import FeatureGrid from "./feature-grid/FeatureGrid.svelte";
	import ClaimsList from "./claims-list/ClaimsList.svelte";
	import Footer from "./Footer.svelte";
</script>

<svelte:head>
	<title>Valegram — bullshit-free Telegram fork</title>
</svelte:head>

<div class="flex w-full justify-center">
	<main class="flex w-full max-w-5xl flex-col gap-16 pt-16">
		<Hero />
		<FeatureGrid />
		<ClaimsList />
		<Footer />
	</main>
</div>
