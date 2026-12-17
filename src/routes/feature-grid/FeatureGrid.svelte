<script>
	import SoonBadge from "#lib/SoonBadge.svelte";
	import img03 from "./03.avif";
	import img32 from "./32.avif";
	import img39 from "./39.avif";
	import img30 from "./30.avif";
	import img02 from "./02.avif";
	import img34 from "./34.avif";
	import img36 from "./36.avif";
	import img22 from "./22.avif";
	import img14 from "./14.avif";
	import img06 from "./06.avif";
	import img16 from "./16.avif";
	import img31 from "./31.avif";
</script>

<div
	class="grid w-full grid-cols-1 gap-px bg-[#E0D8CB] sm:grid-cols-2 md:grid-cols-3"
>
	<div class="feature">
		<div>
			<h2>Ads removed</h2>
			<p>
				All ads removed: sponsored messages, MTProto sponsored row, bot ads,
				news feed ads
			</p>
		</div>
		<img src={img39} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>Premium emojis hidden</h2>
			<p>
				Premium emojis no longer clutter your emoji panel, emoji search or emoji
				suggestions
			</p>
		</div>
		<img src={img32} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>Gifts, rating, crypto hidden</h2>
			<p>Profile and channel gifts, rating system and crypto balance hidden</p>
		</div>
		<img src={img02} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>No annoyances</h2>
			<p>
				Premium annoyances and upsells removed, premium-only features hidden,
				permission popups hidden
			</p>
		</div>
		<img src={img34} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>Invisible to Telegram</h2>
			<p>
				Official api_id and api_hash, certificate spoof, zero network diff:
				indistinguishable from the official apps
			</p>
		</div>
		<img src={img30} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>Unlimited accounts</h2>
			<p>Accounts limit raised from 3 or 4 to 32</p>
		</div>
		<img src={img03} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>Avatar animations disabled</h2>
			<p>Profile picture animations disabled in chat lists and headers</p>
		</div>
		<img src={img36} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>Premium stickers hidden</h2>
			<p>
				Premium stickers removed from your stickers panel and stickers search
			</p>
		</div>
		<img src={img22} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>All app icons unlocked</h2>
			<p>All premium-locked app icons unlocked</p>
		</div>
		<img src={img14} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>Screen protection removed</h2>
			<p>
				Screenshot and screen record protected channels and chats <SoonBadge />
			</p>
		</div>
		<img src={img06} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>Local voice messages STT</h2>
			<p>
				Local transcribation using Telegram's own free AI models <SoonBadge />
			</p>
		</div>
		<img src={img16} alt="" width="128" />
	</div>
	<div class="feature">
		<div>
			<h2>See deleted messages</h2>
			<p>
				All deleted messages are archived locally, just in case <SoonBadge />
			</p>
		</div>
		<img src={img31} alt="" width="128" />
	</div>
</div>

<style lang="postcss">
	@reference "../layout.css";

	.grid .feature {
		@apply flex justify-between gap-8 bg-white p-6 sm:flex-col sm:items-end sm:gap-1 sm:p-4;

		& > div {
			@apply flex w-full flex-col gap-3;

			h2 {
				@apply w-full text-xl leading-5.5 font-semibold tracking-normal text-[#4A422D] xs:text-2xl xs:leading-6 md:max-lg:text-xl lg:leading-5;
			}

			p {
				@apply min-h-14.25 w-full text-sm leading-tight font-normal tracking-normal text-[#8C8C8C] px480:text-base md:max-lg:text-sm;
			}
		}

		img {
			max-width: 100%;
			aspect-ratio: 1 / 1;
			height: fit-content;
		}
	}
</style>
