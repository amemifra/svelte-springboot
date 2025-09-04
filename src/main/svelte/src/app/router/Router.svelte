<script>
  import { hash } from './store'
  import Homepage from '../pages/Homepage.svelte';
  import Notfound from '../pages/Notfound.svelte';

  let route;

  hash.subscribe(val => {
    switch(val) {
      case '':
        route = Homepage;
        break;
      case 'home':
        route = Homepage;
        break;
      default:
        route = Notfound;
    }
  });
</script>

<style>
  main {
    flex-grow: 1;
    background-color: var(--primary-color-2);
    color: var(--second-color);
    padding: 1rem;
  }
</style>

<main>
  <svelte:component this={route}/>
</main>
