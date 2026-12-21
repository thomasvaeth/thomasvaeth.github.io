<script lang="ts">
  import Image from '$lib/components/Image.svelte';
  import type { LetterboxdFeedItem } from '$lib/types/letterboxd-feed';

  const {
    letterboxdFeed = [],
  }: {
    letterboxdFeed?: LetterboxdFeedItem[];
  } = $props();

  const formatMemberRating = (rating: number): string => {
    const normalizedRating = Math.max(0, Math.min(5, Math.round(rating * 2) / 2));

    return `${(normalizedRating / 5) * 100}%`;
  };
</script>

<ul class="Letterboxd">
  {#each letterboxdFeed as { title, link, poster, memberRating } (link)}
    <li>
      <a
        class="Letterboxd__link"
        href={link}
        target="_blank"
        rel="external noopener noreferrer"
        aria-label="{title} on Letterboxd"
      >
        <Image src={poster} alt={title} />
        {#if memberRating !== undefined}
          <span
            class="Letterboxd__rating"
            style:--letterboxd-rating={formatMemberRating(memberRating)}
            role="img"
            aria-label={`${memberRating} out of 5 stars`}
          >
            <span class="Letterboxd__rating--empty" aria-hidden="true">★★★★★</span>
            <span class="Letterboxd__rating--full" aria-hidden="true">★★★★★</span>
          </span>
        {/if}
      </a>
    </li>
  {/each}
</ul>

<style lang="scss">
  @use '../../styles/tools/mixins-media' as media;

  .Letterboxd {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: var(--space-extra-small);

    text-align: center;

    @include media.at('small') {
      grid-template-columns: repeat(4, 1fr);
    }

    &__link {
      display: block;
    }

    &__rating {
      position: relative;

      display: inline-block;

      color: var(--color-black);
      white-space: nowrap;

      &--empty {
        -webkit-text-fill-color: transparent;
        -webkit-text-stroke: 1px currentcolor;
      }

      &--full {
        position: absolute;
        top: 0;
        left: 0;

        width: var(--letterboxd-rating);

        overflow: hidden;
      }
    }
  }
</style>
