<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Tarea 8 - Mapa</ion-title>
        <ion-buttons slot="start">
          <ion-button @click="regresarADatos">
            <ion-icon :icon="arrowBackOutline"></ion-icon>
          </ion-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>
    
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Ubicación en Mapa</ion-title>
        </ion-toolbar>
      </ion-header>
      
      <!-- Tarjeta con información del usuario -->
      <ion-card v-if="datosUsuario" class="tarjeta-usuario">
        <ion-card-content>
          <div class="info-usuario">
            <ion-avatar>
              <ion-icon :icon="personCircleOutline" class="icono-avatar"></ion-icon>
            </ion-avatar>
            <div class="detalles-usuario">
              <h2>{{ datosUsuario.nombre }} {{ datosUsuario.apellido }}</h2>
              <p><ion-icon :icon="locationOutline"></ion-icon> {{ datosUsuario.latitud }}, {{ datosUsuario.longitud }}</p>
              <p v-if="informacionCiudad"><ion-icon :icon="globeOutline"></ion-icon> {{ informacionCiudad }}</p>
            </div>
          </div>
        </ion-card-content>
      </ion-card>
      
      <!-- Contenedor principal del mapa -->
      <div class="contenedor-mapa">
        <div id="mapa" ref="contenedorMapa"></div>
      </div>
      
      <!-- Botones de acción flotantes -->
      <ion-fab vertical="bottom" horizontal="end" slot="fixed">
        <ion-fab-button @click="centrarEnMarcador">
          <ion-icon :icon="locateOutline"></ion-icon>
        </ion-fab-button>
      </ion-fab>
      
      <!-- Indicador de carga -->
      <ion-loading
        :is-open="estaCargando"
        message="Cargando mapa y ubicación..."
      ></ion-loading>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';
import { useRouter } from 'vue-router';
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonCard,
  IonCardContent,
  IonButton,
  IonButtons,
  IonIcon,
  IonAvatar,
  IonFab,
  IonFabButton,
  IonLoading,
  alertController,
  toastController
} from '@ionic/vue';
import {
  arrowBackOutline,
  personCircleOutline,
  locationOutline,
  globeOutline,
  locateOutline
} from 'ionicons/icons';
import * as L from 'leaflet';

const router = useRouter();
const contenedorMapa = ref<HTMLElement>();
const datosUsuario = ref<any>(null);
const informacionCiudad = ref('');
const estaCargando = ref(true);
let mapa: L.Map | null = null;
let marcadorUsuario: L.Marker | null = null;

onMounted(async () => {
  // Recuperar datos del usuario desde sessionStorage
  const datosGuardados = sessionStorage.getItem('datosUsuarioTarea8');
  if (datosGuardados) {
    datosUsuario.value = JSON.parse(datosGuardados);
    await configurarMapa();
  } else {
    // Si no hay datos guardados, mostrar alerta y redirigir
    const alerta = await alertController.create({
      header: 'Sin datos de usuario',
      message: 'No se encontraron datos del usuario. Por favor ingresa los datos primero.',
      buttons: [{
        text: 'Ir a Datos',
        handler: () => {
          router.push('/tabs/tab1');
        }
      }]
    });
    await alerta.present();
  }
});

onUnmounted(() => {
  // Limpiar recursos del mapa al salir del componente
  if (mapa) {
    mapa.remove();
    mapa = null;
  }
});

// Comentario: Lisbeth de jesus geronimo - 20230287 - Función principal para configurar el mapa con Leaflet, crear marcador y mostrar información de ubicación
const configurarMapa = async () => {
  try {
    if (!datosUsuario.value) return;
    
    const latitud = parseFloat(datosUsuario.value.latitud);
    const longitud = parseFloat(datosUsuario.value.longitud);
    
    // Verificar que las coordenadas sean válidas
    if (isNaN(latitud) || isNaN(longitud)) {
      throw new Error('Coordenadas inválidas');
    }
    
    // Esperar un poco para asegurar que el DOM esté listo
    await new Promise(resolve => setTimeout(resolve, 100));
    
    // Inicializar el mapa centrado en las coordenadas del usuario
    mapa = L.map('mapa').setView([latitud, longitud], 15);
    
    // Agregar capa de tiles de OpenStreetMap
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      attribution: '© OpenStreetMap contributors | Tarea 8',
      maxZoom: 19,
      minZoom: 3
    }).addTo(mapa);
    
    // Obtener información de la ciudad usando reverse geocoding
    informacionCiudad.value = await obtenerInformacionCiudad(latitud, longitud);
    
    // Crear un marcador con el icono predeterminado de Leaflet
    marcadorUsuario = L.marker([latitud, longitud]).addTo(mapa);
    
    // Configurar el contenido del popup que aparece al hacer clic en el marcador
    const contenidoPopup = `
      <div class="popup-marcador">
        <div class="cabecera-popup">
          <h3>👤 ${datosUsuario.value.nombre} ${datosUsuario.value.apellido}</h3>
        </div>
        <div class="contenido-popup">
          <p><strong>📍 Ciudad/País:</strong><br>${informacionCiudad.value}</p>
          <p><strong>🗺️ Coordenadas:</strong><br>Latitud: ${latitud}<br>Longitud: ${longitud}</p>
          <p><strong>🕐 Fecha de registro:</strong><br>${new Date().toLocaleString('es-ES')}</p>
        </div>
      </div>
    `;
    
    // Vincular el popup al marcador
    marcadorUsuario.bindPopup(contenidoPopup, {
      maxWidth: 280,
      className: 'popup-personalizado'
    });
    
    // Mostrar el popup automáticamente
    marcadorUsuario.openPopup();
    
    // Agregar evento de clic al marcador para mostrar detalles adicionales
    marcadorUsuario.on('click', () => {
      mostrarDetallesCompletos();
    });
    
    estaCargando.value = false;
    
    // Mostrar mensaje de éxito
    const toast = await toastController.create({
      message: '✅ Mapa cargado correctamente',
      duration: 2500,
      position: 'bottom',
      color: 'success'
    });
    await toast.present();
    
  } catch (error) {
    console.error('Error al configurar el mapa:', error);
    estaCargando.value = false;
    
    const alerta = await alertController.create({
      header: 'Error al cargar mapa',
      message: 'No se pudo cargar el mapa. Verifica tu conexión a internet e intenta nuevamente.',
      buttons: ['Entendido']
    });
    await alerta.present();
  }
};

// Función para obtener información de la ciudad usando el servicio de geocodificación inversa
const obtenerInformacionCiudad = async (lat: number, lng: number): Promise<string> => {
  try {
    const respuesta = await fetch(
      `https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lng}&addressdetails=1&accept-language=es`
    );
    
    if (!respuesta.ok) {
      throw new Error(`Error HTTP: ${respuesta.status}`);
    }
    
    const datos = await respuesta.json();
    
    if (datos && datos.address) {
      // Extraer información relevante de la dirección
      const ciudad = datos.address.city || 
                    datos.address.town || 
                    datos.address.village || 
                    datos.address.municipality || 
                    'Ciudad no identificada';
      
      const estado = datos.address.state || datos.address.province || '';
      const pais = datos.address.country || 'País no identificado';
      
      // Formar la cadena de ubicación
      return `${ciudad}${estado ? ', ' + estado : ''}, ${pais}`;
    }
    
    return 'Ubicación no disponible';
  } catch (error) {
    console.error('Error al obtener información de la ciudad:', error);
    return 'Error al obtener ubicación';
  }
};

// Función para mostrar detalles completos del marcador en una alerta
const mostrarDetallesCompletos = async () => {
  if (!datosUsuario.value) return;
  
  const alerta = await alertController.create({
    header: `📍 ${datosUsuario.value.nombre} ${datosUsuario.value.apellido}`,
    message: `
      <div style="text-align: left;">
        <p><strong>🏙️ Ubicación:</strong><br>${informacionCiudad.value}</p>
        <p><strong>📐 Coordenadas:</strong><br>
           Latitud: ${datosUsuario.value.latitud}<br>
           Longitud: ${datosUsuario.value.longitud}</p>
        <p><strong>📅 Registrado:</strong><br>${new Date().toLocaleDateString('es-ES')} a las ${new Date().toLocaleTimeString('es-ES')}</p>
      </div>
    `,
    buttons: [
      {
        text: 'Cerrar',
        role: 'cancel'
      },
      {
        text: 'Centrar Mapa',
        handler: () => {
          centrarEnMarcador();
        }
      }
    ]
  });
  await alerta.present();
};

// Función para centrar el mapa en la ubicación del marcador
const centrarEnMarcador = () => {
  if (mapa && marcadorUsuario) {
    mapa.setView(marcadorUsuario.getLatLng(), 16);
    marcadorUsuario.openPopup();
  }
};

// Función para regresar a la página de datos
const regresarADatos = () => {
  router.push('/tabs/tab1');
};
</script>

<style scoped>
.tarjeta-usuario {
  margin: 16px;
  border-radius: 12px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.1);
}

.info-usuario {
  display: flex;
  align-items: center;
  gap: 16px;
}

.icono-avatar {
  font-size: 48px;
  color: var(--ion-color-primary);
}

.detalles-usuario h2 {
  margin: 0 0 8px 0;
  color: var(--ion-color-primary);
  font-weight: 600;
  font-size: 1.2em;
}

.detalles-usuario p {
  margin: 4px 0;
  color: var(--ion-color-medium);
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.9em;
}

.contenedor-mapa {
  height: 450px;
  margin: 16px;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 6px 20px rgba(0,0,0,0.15);
  border: 2px solid var(--ion-color-light);
}

#mapa {
  height: 100%;
  width: 100%;
}

/* Estilos globales para el popup personalizado */
:global(.popup-personalizado .leaflet-popup-content-wrapper) {
  border-radius: 12px;
  box-shadow: 0 6px 20px rgba(0,0,0,0.2);
  border: 1px solid var(--ion-color-light);
}

:global(.popup-marcador) {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  max-width: 260px;
}

:global(.cabecera-popup h3) {
  margin: 0 0 12px 0;
  color: var(--ion-color-primary);
  font-size: 16px;
  font-weight: 600;
  border-bottom: 2px solid var(--ion-color-light);
  padding-bottom: 8px;
}

:global(.contenido-popup p) {
  margin: 10px 0;
  font-size: 13px;
  line-height: 1.4;
  color: var(--ion-color-dark);
}
</style>