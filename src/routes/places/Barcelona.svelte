<main>
<h1>BARCELONA</h1>
<div id="Barcelona" class="row">

    <div class="column">

    </div>
    <div class="column">

    </div>
    <div class="column">

    </div>
  </div>
</main>
<style>

main{
  padding-left: 1vw; 
  padding-right: 1vw;
  padding-bottom: 2vw;
  padding-top: 20px;
  background-color: rgb(46, 10, 25); 
  color: rgb(232,239,238);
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