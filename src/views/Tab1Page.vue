<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Tarea 8 - Datos</ion-title>
      </ion-toolbar>
    </ion-header>
    
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Ingreso de Datos</ion-title>
        </ion-toolbar>
      </ion-header>
      
      <div class="container">
        <ion-card>
          <ion-card-header>
            <ion-card-title>Datos del Usuario</ion-card-title>
            <ion-card-subtitle>Completa todos los campos para ver tu ubicación en el mapa</ion-card-subtitle>
          </ion-card-header>
          
          <ion-card-content>
            <!-- Comentario: Lisbeth de jesus geronimo - 20230287 - Formulario de entrada para capturar nombre, apellido y coordenadas del usuario -->
            <ion-item>
              <ion-label position="floating">Nombre *</ion-label>
              <ion-input 
                v-model="datosUsuario.nombre" 
                type="text"
                placeholder="Ingresa tu nombre"
                :clear-input="true"
              ></ion-input>
            </ion-item>
            
            <ion-item>
              <ion-label position="floating">Apellido *</ion-label>
              <ion-input 
                v-model="datosUsuario.apellido" 
                type="text"
                placeholder="Ingresa tu apellido"
                :clear-input="true"
              ></ion-input>
            </ion-item>
            
            <ion-item>
              <ion-label position="floating">Latitud *</ion-label>
              <ion-input 
                v-model="datosUsuario.latitud" 
                type="number"
                placeholder="Ejemplo: 18.4861"
                step="any"
              ></ion-input>
            </ion-item>
            
            <ion-item>
              <ion-label position="floating">Longitud *</ion-label>
              <ion-input 
                v-model="datosUsuario.longitud" 
                type="number"
                placeholder="Ejemplo: -69.9312"
                step="any"
              ></ion-input>
            </ion-item>
            
            <!-- Mostrar mensaje de validación si hay errores -->
            <div class="mensaje-validacion" v-if="!esFormularioValido && yaIntentoEnviar">
              <ion-text color="danger">
                <p><ion-icon :icon="alertCircleOutline"></ion-icon> Por favor completa todos los campos correctamente</p>
              </ion-text>
            </div>
            
            <ion-button 
              expand="block" 
              @click="navegarAlMapa"
              :disabled="!esFormularioValido"
              class="ion-margin-top boton-siguiente"
            >
              <ion-icon :icon="arrowForwardOutline" slot="end"></ion-icon>
              Siguiente
            </ion-button>
            
            <!-- Botón para usar coordenadas de ejemplo -->
            <ion-button 
              expand="block" 
              fill="outline"
              @click="usarEjemplo"
              class="ion-margin-top"
            >
              <ion-icon :icon="locationOutline" slot="start"></ion-icon>
              Usar ejemplo (Santo Domingo, RD)
            </ion-button>
          </ion-card-content>
        </ion-card>
        
        <!-- Card con información adicional -->
        <ion-card>
          <ion-card-header>
            <ion-card-title>¿Cómo obtener coordenadas?</ion-card-title>
          </ion-card-header>
          <ion-card-content>
            <ion-list>
              <ion-item>
                <ion-icon :icon="globeOutline" slot="start"></ion-icon>
                <ion-label>
                  <h3>Google Maps</h3>
                  <p>Haz clic derecho en cualquier punto del mapa</p>
                </ion-label>
              </ion-item>
              <ion-item>
                <ion-icon :icon="phonePortraitOutline" slot="start"></ion-icon>
                <ion-label>
                  <h3>Aplicaciones GPS</h3>
                  <p>Usa apps como GPS Coordinates</p>
                </ion-label>
              </ion-item>
            </ion-list>
          </ion-card-content>
        </ion-card>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { useRouter } from 'vue-router';
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardSubtitle,
  IonCardContent,
  IonItem,
  IonLabel,
  IonInput,
  IonButton,
  IonIcon,
  IonText,
  IonList,
  alertController
} from '@ionic/vue';
import { 
  arrowForwardOutline, 
  locationOutline, 
  alertCircleOutline,
  globeOutline,
  phonePortraitOutline
} from 'ionicons/icons';

// Interfaces para mejor tipado
interface DatosUsuario {
  nombre: string;
  apellido: string;
  latitud: string;
  longitud: string;
}

const router = useRouter();
const yaIntentoEnviar = ref<boolean>(false);

// Objeto reactivo para almacenar los datos del usuario
const datosUsuario = ref<DatosUsuario>({
  nombre: '',
  apellido: '',
  latitud: '',
  longitud: ''
});

// Computed property para validar que todos los campos estén completos y sean válidos
const esFormularioValido = computed(() => {
  const { nombre, apellido, latitud, longitud } = datosUsuario.value;
  
  // Verificar que los campos no estén vacíos
  if (!nombre.trim() || !apellido.trim() || !latitud.trim() || !longitud.trim()) {
    return false;
  }
  
  // Convertir a números y validar rangos
  const lat = Number(latitud);
  const lng = Number(longitud);
  
  // Verificar que sean números válidos
  if (isNaN(lat) || isNaN(lng)) {
    return false;
  }
  
  // Verificar rangos válidos para coordenadas
  return lat >= -90 && lat <= 90 && lng >= -180 && lng <= 180;
});

// Función para navegar al mapa con los datos del usuario
const navegarAlMapa = async () => {
  yaIntentoEnviar.value = true;
  
  if (!esFormularioValido.value) {
    const alerta = await alertController.create({
      header: 'Datos incompletos',
      message: 'Por favor completa todos los campos con valores válidos antes de continuar.',
      buttons: ['Entendido']
    });
    await alerta.present();
    return;
  }
  
  try {
    // Guardar los datos en sessionStorage para acceder desde la página del mapa
    sessionStorage.setItem('datosUsuarioTarea8', JSON.stringify(datosUsuario.value));
    
    // Mostrar confirmación antes de navegar
    const confirmacion = await alertController.create({
      header: 'Datos guardados',
      message: `Hola ${datosUsuario.value.nombre} ${datosUsuario.value.apellido}! Tus datos han sido guardados correctamente.`,
      buttons: [{
        text: 'Ver en Mapa',
        handler: () => {
          router.push('/tabs/tab2');
        }
      }]
    });
    await confirmacion.present();
    
  } catch (error) {
    console.error('Error al guardar los datos:', error);
    
    const errorAlert = await alertController.create({
      header: 'Error',
      message: 'Hubo un problema al guardar los datos. Por favor intenta nuevamente.',
      buttons: ['OK']
    });
    await errorAlert.present();
  }
};

// Función para cargar datos de ejemplo (Santo Domingo, República Dominicana)
const usarEjemplo = () => {
  datosUsuario.value = {
    nombre: 'Juan',
    apellido: 'Pérez',
    latitud: '18.4861',
    longitud: '-69.9312'
  };
};
</script>

<style scoped>
.container {
  padding: 20px;
}

ion-card {
  margin: 16px 0;
  border-radius: 12px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.1);
}

ion-item {
  margin: 10px 0;
  --border-radius: 8px;
}

.mensaje-validacion {
  margin: 16px 0;
  padding: 12px;
  background-color: rgba(245, 101, 101, 0.1);
  border-radius: 8px;
  border-left: 4px solid var(--ion-color-danger);
}

.mensaje-validacion ion-icon {
  margin-right: 8px;
  vertical-align: middle;
}

.boton-siguiente {
  --border-radius: 8px;
  height: 50px;
  font-weight: 600;
}

ion-button {
  --border-radius: 8px;
}

ion-list {
  background: transparent;
}

ion-card-title {
  color: var(--ion-color-primary);
}
</style>