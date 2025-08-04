<script>
import axios from "axios";

export default {
  data() {
    return {
      city: "",
      error: "",
      info: null,
    };
  },
  computed: {
    cityName() {
      return "~" + this.city + "~";
    },
    showTemp() {
      return "Температура: " + this.info.main.temp;
    },
    showFeelsLike() {
      return "Ощущается как: " + this.info.main.feels_like;
    },
    showMinTemp() {
      return "Минимальная температура: " + this.info.main.temp_min;
    },
    showMaxTemp() {
      return "Максимальная температура " + this.info.main.temp_max;
    },
  },
  methods: {
    getWeather() {
      if (this.city.trim().length < 2) {
        this.error = "Название должно быть больше одной буквы";
        return false;
      }
      this.error = "";

      axios
        .get(
          `https://api.openweathermap.org/data/2.5/weather?q=${this.city}&units=metric&appid=312c81910d8f02392a289969f35484ff`
        )
        .then((res) => (this.info = res.data));
    },
  },
};
</script>

<template>
  <div class="wrapper">
    <h1>Погодное приложение</h1>
    <p>Погода в {{ city == "" ? "вашем городе" : cityName }}</p>
    <input type="text" v-model="city" placeholder="город..." />
    <button v-if="city != ''" @click="getWeather()">Узнать погоду</button>
    <button disabled v-else>Введите название горорда</button>
    <p class="error">{{ error }}</p>
    <div v-if="info != null">
      <p>{{ showTemp }}</p>
      <p>{{ showFeelsLike }}</p>
      <p>{{ showMinTemp }}</p>
      <p>{{ showMaxTemp }}</p>
    </div>
  </div>
</template>

<style scoped>
.wrapper {
  width: 700px;
  height: 400px;
  border-radius: 50px;
  border: 5px solid #01412e;
  padding: 20px;
  background: #324599;
  background: #335;
  text-align: center;
}

.wrapper h1 {
  margin-top: 50px;
}

.wrapper p {
  margin-top: 20px;
  color: yellow;
}

.wrapper input {
  margin-top: 30px;
  background: transparent;
  border: none;
  outline: none;
  border-bottom: 2px solid #01412e;
  font-size: 20px;
  color: antiquewhite;
  padding: 5px 10px;

  &:focus {
    border-bottom-color: lime;
  }
}

.wrapper button {
  font-size: 22px;
  background: #01412e;
  color: yellow;
  border: none;
  border-radius: 10px;
  margin-left: 20px;
  padding: 10px 15px;
  cursor: pointer;
  transition: transform 0.5s ease;

  &:hover {
    background-color: lime;
    color: #020024;
    transform: scale(1.2) translateY(-5px);
  }
}

.wrapper button:disabled {
  background: grey;
  cursor: not-allowed;
}

.error {
  font-size: 18px;
}
</style>
