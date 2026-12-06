<h1>San Francisco - December 2023</h1>
<div id="San Francisco" class="row">
    <div class="column">
        <img src="https://live.staticflickr.com/65535/55692600545_7e872c4e0a_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55691194082_7b9b45c591_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55692308638_947e845334_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55691192472_fe0d683ba8_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55691192472_fe0d683ba8_b.jpg" alt="" />
    </div>
    <div class="column">
        <img src="https://live.staticflickr.com/65535/55692598600_ff97a65776_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55692190651_6ba1793d64_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55692308523_6e078224fd_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55692308568_f6481ccb40_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55691192472_fe0d683ba8_b.jpg" alt="" />
    </div>
    <div class="column">
        <img src="https://live.staticflickr.com/65535/55692373374_99bb8435a1_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55691192442_cf97e6cc41_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55691192452_e132a237ff_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55691192442_cf97e6cc41_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55692308638_947e845334_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55691192472_fe0d683ba8_b.jpg" alt="" />
    </div>
    <div class="column">
        <img src="https://live.staticflickr.com/65535/55691192262_ed00d39623_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55692373064_ed484ed6db_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55692373064_ed484ed6db_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55692373064_ed484ed6db_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55692373064_ed484ed6db_b.jpg" alt="" />
        <img src="https://live.staticflickr.com/65535/55692308638_947e845334_b.jpg" alt="" />
    </div>
</div>

<style>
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