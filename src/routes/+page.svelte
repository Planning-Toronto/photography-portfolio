<script>
    import Beijing from "./places/Beijing.svelte";
    import Kyoto from "./places/Kyoto.svelte";
    import Taiwan from "./places/Taiwan.svelte";
    import Barcelona from "./places/Barcelona.svelte";
    import SanFrancisco from "./places/San Francisco.svelte";
    import Lisbon from "./places/Lisbon.svelte";
    import HoChiMinh from "./places/Ho Chi Minh.svelte";
    import HongKong from "./places/Hong Kong.svelte";
    import Macau from "./places/Macau.svelte";
   
/*
rgb(208, 185, 71)
rgb(206, 210, 209)
rgb(228, 213, 204)
rgb(53, 68, 76)

perhaps add a map
*/

</script>
<header>
  <h1>Join Me on My <br>Urban Exploration</h1>
</header>

<section class="trip-section beijing-theme" style = "background-color: rgb(208, 185, 71); color: rgb(53, 68, 76);">
  <Beijing />
</section>

<section class="trip-section kyoto-theme" style = "background-color: rgb(206, 210, 209); color: rgb(53, 68, 76);">
  <Kyoto />
</section>

<section class="trip-section taiwan-theme" style = "background-color: rgb(228, 213, 204); color: rgb(53, 68, 76);">
  <Taiwan />
</section>



<section class="trip-section barcelona-theme" style = "background-color: rgb(53, 68, 76); color: rgb(206, 210, 209);">
  <Barcelona />
</section>

<section class="trip-section lisbon-theme" style = "background-color: rgb(208, 185, 71); color: rgb(0, 50, 104);">
  <Lisbon />
</section>

<section class="trip-section sf-theme" style = "background-color: rgb(228, 213, 204); color: rgb(53, 68, 76);">
  <SanFrancisco />
</section>

<section class="trip-section hcmc-theme" style = "background-color: rgb(208, 185, 71); color: rgb(53, 68, 76);">
  <HoChiMinh />
</section>

<section class="trip-section hkg-theme" style = "background-color: rgb(208, 185, 71); color: rgb(53, 68, 76);">
  <HongKong />
</section>

<section class="trip-section macau-theme" style = "background-color: rgb(208, 185, 71); color: rgb(53, 68, 76);">
  <Macau />
</section>

<style>
*, *::before, *::after {
  box-sizing: border-box;
}

:global(body) {
  margin: 0;
  background-color: rgb(206, 210, 209);
  overflow-x: hidden;
}

header {
  color: rgb(53, 68, 76);
  padding: 2vw;
  font-family: Garamond, serif;
}

header h1 {
  color: rgb(53, 68, 76);
  text-align: left;
  font-size: clamp(2.5rem, 6.5vw, 6.5rem);
  margin: 0;
}

.trip-section {
  width: 100%;
  padding: 2vw;
  font-family: Garamond, serif;
  text-align: left;
}

.trip-section h1 {
  font-size: clamp(2rem, 5vw, 3.0rem);
  margin: 0 0 1rem 0;
}


.row {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
}

.column {
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-width: 0;
}

.column img {
  width: 100%;
  height: auto;
  display: block;
}

@media (max-width: 768px) {
  .row {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>