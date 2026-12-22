<script lang="ts">
  import Dialog from '$lib/components/Dialog.svelte';
  import Image from '$lib/components/Image.svelte';
  import Letterboxd from '$lib/components/Letterboxd.svelte';
  import Section from '$lib/components/Section.svelte';
  import TextBlock from '$lib/components/TextBlock.svelte';
  import type { LetterboxdFeedItem } from '$lib/types/letterboxd-feed';

  const {
    letterboxdFeed = [],
  }: {
    letterboxdFeed?: LetterboxdFeedItem[];
  } = $props();

  let open = $state(false);

  const links = [
    {
      title: 'Email',
      link: 'mailto:thomas.vaeth@gmail.com',
    },
    {
      title: 'LinkedIn',
      link: 'https://www.linkedin.com/in/thomasvaeth',
    },
  ];

  const openDialog = () => {
    if (open) {
      return;
    }

    open = true;
  };
</script>

<header class="Header">
  <ul class="Header__list">
    <li>
      <button
        type="button"
        class="Header__link"
        aria-haspopup="dialog"
        aria-controls="dialog"
        aria-expanded={open}
        onclick={openDialog}
      >
        About
      </button>
    </li>
    {#each links as { title, link } (link)}
      <li>
        <a
          class="Header__link"
          href={link}
          target={title !== 'Email' ? '_blank' : undefined}
          rel="external noopener noreferrer"
        >
          {title}
        </a>
      </li>
    {/each}
  </ul>
</header>

<Dialog class="Header__dialog" bind:open>
  <Section>
    <TextBlock variant="1" heading="About" contentSize="large">
      <p>Over the past 10+ years, I have worked on design systems, component libraries, and frontend architecture.</p>
      <p>
        I currently work at Netflix as a Software Engineer on the Hawkins design system across web and TV. I work with
        designers and engineers to decide what belongs in the system, how components should behave on each platform, and
        what teams need to use them.
      </p>
      <p>
        Before Netflix, I helped architect the design system behind Square’s public website at Block. Earlier in my
        career, I built components and prototyped new ideas with product teams at Redfin. I also helped rebuild the
        homepage and search results at Getty Images.
      </p>
    </TextBlock>
  </Section>

  <Section>
    <TextBlock variant="1" heading="Life" contentSize="large">
      <p>Based in Ballard, Seattle.</p>
    </TextBlock>

    <div class="Header__images">
      <Image src="/about/running.jpg" alt="Running" />
      <Image src="/about/chili.jpg" alt="Chili" />
    </div>

    <TextBlock variant="1" contentSize="large">
      <p>
        Outside of work I enjoy running, making pizza, reading fiction, collecting vintage t&#8209;shirts, and spending
        time with my Long-haired Chihuahua, Chili.
      </p>
      <p>I also keep track of the movies I watch on Letterboxd.</p>
    </TextBlock>

    {#if letterboxdFeed.length > 0}
      <Letterboxd {letterboxdFeed} />
    {/if}
  </Section>
</Dialog>

<style lang="scss">
  @use '../../styles/tools/extends';
  @use '../../styles/tools/mixins' as mixins;
  @use '../../styles/tools/mixins-media' as media;

  .Header {
    @include mixins.full-width-border-before($bottom: 0);

    position: sticky;
    top: 0;
    z-index: 99;

    padding: var(--space-small) var(--space-medium);

    background-color: var(--color-gray);

    &__list {
      display: flex;
      justify-content: center;
      gap: var(--space-small);
    }

    &__link {
      @extend %action-transition;
    }

    &__images {
      display: grid;
      grid-template-columns: 1fr;
      gap: var(--space-small);

      @include media.at('small') {
        grid-template-columns: repeat(2, 1fr);
      }

      :global(.Image) {
        padding: var(--space-small);
      }
    }
  }

  :global {
    .Header {
      &__dialog {
        .Section {
          @extend %full-width-border-reset;
        }

        // .Image {
        //   filter: grayscale(1);
        // }
      }
    }
  }
</style>
