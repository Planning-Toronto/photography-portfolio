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
  import Vancouver from "./places/Vancouver.svelte"
  import Toronto from "./places/Toronto.svelte"
  import Montreal from "./places/Montreal.svelte"
  import Panels from "./Panels.svelte"
</script>

<header>
  <h1>My Urban Exploration</h1>
  <p>By Michael Liu</p>
  <h3>
    <a href="#toronto">TORONTO</a> |
    <a href="#beijing">BEIJING</a> |
    <a href="#kyoto">KYOTO</a> |
    <a href="#taiwan">TAIWAN</a> |
    <a href="#hongkong">HONG KONG</a> |
    <a href="#macau">MACAU</a> |
    <a href="#hochiminh">HO CHI MINH</a> |
    <a href="#vancouver">VANCOUVER</a> |
    <a href="#barcelona">BARCELONA</a> |
    <a href="#lisbon">LISBON</a> |
    <a href="#montreal">MONTREAL</a> |
    <a href="#sanfrancisco">SAN FRANCISCO</a> 
    
  
  </h3>
</header>

<section id="toronto" class="trip-section">
  <Toronto />
</section>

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

<section id="macau" class="trip-section">
  <Macau />
</section>

<section id="hochiminh" class="trip-section">
  <HoChiMinh />
</section>

<section id="vancouver" class="trip-section">
  <Vancouver />
</section>

<section id="barcelona" class="trip-section">
  <Barcelona />
</section>

<section id="lisbon" class="trip-section">
  <Lisbon />
</section>

<section id="montreal" class="trip-section">
  <Montreal />
</section>
<section id="sanfrancisco" class="trip-section">
  <SanFrancisco />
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
    font-family: Garamond, serif;
    text-align: center;
    margin: 0;
    
    color: rgb(53, 68, 76);

  }
  header h1 {
    padding: 20px 0 0 0; 
    font-size: clamp(2.5rem, 6.5vw, 6.5rem);
  }
  
  header p{
    font-size: clamp(0.6rem, 5vw, 2rem);
  }

  header h3 {
    padding: 30px;
    padding-top: 5px;
    font-size: clamp(0.8rem, 3vw, 1.1rem);
  }

  header a {
    padding: 0px;
    text-align: center;
    color: rgb(53, 68, 76);
    font-size: clamp(0.8rem, 3vw, 1.1rem);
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


  @media (max-width: 768px) {
  .trip-section {
    letter-spacing: clamp(0rem, 2vw, 1.1rem);
    font-size: clamp(1rem, 2vw, 2rem);
  }
}
</style>