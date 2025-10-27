<template>
  <div class="py-4">
    <div class="container">
      <div class="row justify-content-center">
        <div class="col-md-8">

          <div class="card shadow-sm">
            <div class="card-header bg-dark text-white">
              <h5 class="mb-0">Conversor de Temperatura (°C → °F / °K)</h5>
            </div>
            <div class="card-body">

              <div class="form-group">
                <label for="celsius">Grados Celsius (admite negativos)</label>
                <input id="celsius" type="number" step="any" class="form-control" v-model.number="gradosCelsius"
                  placeholder="Ej: -5, 0, 12.3" />
                <small class="form-text text-muted">
                  Se convierte automaticamente y se colorea segun el rango.
                </small>
              </div>
              <hr>
              <p :class="claseColor" class="lead mb-1">
                Fahrenheit: <strong>{{ textoFahrenheit }}</strong>
              </p>
              <p :class="claseColor" class="lead">
                Kelvin: <strong>{{ textoKelvin }}</strong>
              </p>

            </div>
          </div>

          <p class="mt-4">
            <strong>Respuestas (Multiple Choice):</strong>
            1) c — 2) c — 3) a
          </p>

        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      gradosCelsius: null
    }
  },
  computed: {
    gradosFahrenheit() {
      return Number.isFinite(this.gradosCelsius)
        ? (this.gradosCelsius * 9 / 5) + 32
        : null
    },
    gradosKelvin() {
      return Number.isFinite(this.gradosCelsius)
        ? this.gradosCelsius + 273.15
        : null
    },

    textoFahrenheit() {
      return this.gradosFahrenheit === null
        ? '—'
        : this.gradosFahrenheit.toFixed(2) + ' °F'
    },
    textoKelvin() {
      return this.gradosKelvin === null
        ? '—'
        : this.gradosKelvin.toFixed(2) + ' °K'
    },

    claseColor() {
      if (!Number.isFinite(this.gradosCelsius)) return 'text-muted'
      if (this.gradosCelsius <= 0) return 'text-primary'  
      if (this.gradosCelsius > 15) return 'text-danger'   
      return 'text-magenta'                                
    }
  }
}
</script>

<style>
.text-magenta {
  color: #ff00ff;
}
</style>