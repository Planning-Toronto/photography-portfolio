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
</script>

<header>
  <h1>My Urban Exploration</h1>
  <p>By Michael Liu</p>
  <h3>
    <a href="#beijing">BEIJING</a> |
    <a href="#kyoto">KYOTO</a> |
    <a href="#taiwan">TAIWAN</a> |
    <a href="#hongkong">HONG KONG</a> |
    <a href="#hochiminh">HO CHI MINH</a> |
    <a href="#barcelona">BARCELONA</a> |
    <a href="#lisbon">LISBON</a> |
    <a href="#sanfrancisco">SAN FRANCISCO</a> |
    <a href="#macau">MACAU</a>
  </h3>
</header>

<section id="beijing" class="trip-section">
  <Beijing />
</section>

<section id="kyoto" class="trip-section">
  <Kyoto />
</section>

<section id="taiwan" class="trip-section">
  <Taiwan />
</section>

<section id="hongkong" class="trip-section">
  <HongKong />
</section>

<section id="hochiminh" class="trip-section">
  <HoChiMinh />
</section>

<section id="barcelona" class="trip-section">
  <Barcelona />
</section>

<section id="lisbon" class="trip-section">
  <Lisbon />
</section>

<section id="sanfrancisco" class="trip-section">
  <SanFrancisco />
</section>

<section id="macau" class="trip-section">
  <Macau />
</section>

<style>
  :global(html) {
    scroll-behavior: smooth;
  }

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

  a{
    color: rgb(53, 68, 76);
    font-family: Garamond, serif;
  }

  header h1 {
    color: rgb(53, 68, 76);
    text-align: center;
    font-size: clamp(2.5rem, 6.5vw, 6.5rem);
    margin: 0;
  }
  p{
    color: rgb(53, 68, 76);
    text-align: center;
    font-size: clamp(1.0rem, 6.5vw, 0.5rem);
    margin: 0;
  }

  header h3 {
    color: rgb(53, 68, 76);
    text-align: center;
    padding-top: 5px;
    font-size: clamp(1.0rem, 6.5vw, 0.2rem);
    margin: 0;
  }

  .trip-section {
    width: 100vw;
    padding-top: 1vh;
    scroll-margin-top: 16px;
    font-family: Garamond, serif;
    text-align: center;
    letter-spacing: 30px;
    font-size: clamp(1rem, 2vw, 2rem);
  }

  .trip-section h1{
    font-family: Garamond, serif;
    text-align: center;
    letter-spacing: 30px;
    font-size: clamp(1rem, 2vw, 2rem);
  
}


  /* SCROLL BARS */
  ::-webkit-scrollbar {
    width: 5px;
  }

  ::-webkit-scrollbar-track {
    box-shadow: inset 0 0 5px grey;
    border-radius: 5px;
  }

  ::-webkit-scrollbar-thumb {
    background: #41729f;
    border-radius: 5px;
  }

  ::-webkit-scrollbar-thumb:hover {
    background: #41729f;
  }
</style>