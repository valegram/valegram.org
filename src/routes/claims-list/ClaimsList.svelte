<script>
	import img15 from "./15.avif";
	import img04 from "./04.avif";
	import img09 from "./09.avif";
</script>

<div class="flex flex-col items-center gap-12 px480:gap-8 px-6 xs:px-8">
	<div class="claim">
		<div>
			<h2>Independent reproducible builds</h2>
			<p>
				Valegram is reproducible, meaning all releases can be rebuilt from the
				<a href="https://git.valegram.org/valegram">source code</a>. Two
				independent CI machines rebuild each release and a GitHub runner does it
				as well, adding
				<a href="https://github.com/valegram/valegram-android/attestations/">
					provenance attestation certificate
				</a>.
			</p>
		</div>
		<img src={img15} alt="" />
	</div>
	<div class="claim">
		<div>
			<h2>Transparent, audit-able diff</h2>
			<p>
				Valegram does not add any features or anything else beside its set goal
				— remove bullshit from Telegram. You can <a
					href="https://git.valegram.org/valegram/valegram-android/compare/upstream...master"
				>
					audit the entire diff
				</a> in one evening or feed it to your favorite AI.
			</p>
		</div>
		<img src={img04} alt="" />
	</div>
	<div class="claim">
		<div>
			<h2>Secure, solid and up-to-date</h2>
			<p>
				Valegram intentionally keeps the fork diff small for quick upstream
				merges back to the tree, reviews all code thoroughly and tests each
				release before it’s going live.
			</p>
		</div>
		<img src={img09} alt="" />
	</div>
</div>

<style lang="postcss">
	@reference "../layout.css";

	.claim {
		@apply flex w-full max-w-3xl items-center justify-between gap-6 max-px480:flex-col px480:gap-10 sm:gap-12;

		& > div {
			@apply flex flex-col gap-4;

			h2 {
				@apply text-xl leading-tight font-semibold tracking-normal sm:text-2xl;
			}

			p {
				@apply max-w-103 text-sm leading-tight font-normal tracking-normal text-[#8C8C8C] sm:text-base;
			}
		}

		img {
			@apply size-30 sm:size-50;
		}
	}
</style>
