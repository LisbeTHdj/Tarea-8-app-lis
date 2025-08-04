<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Tarea 8 - Información</ion-title>
      </ion-toolbar>
    </ion-header>
    
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Información</ion-title>
        </ion-toolbar>
      </ion-header>
      
      <div class="container">
        <!-- Información del proyecto -->
        <ion-card>
          <ion-card-header>
            <ion-card-title>📱 Acerca de Tarea 8</ion-card-title>
            <ion-card-subtitle>Aplicación de Mapas con Ionic + Vue.js</ion-card-subtitle>
          </ion-card-header>
          <ion-card-content>
            <p>Esta aplicación permite a los usuarios ingresar sus datos personales y coordenadas geográficas para visualizar su ubicación en un mapa interactivo.</p>
            
            <h3>🎯 Características principales:</h3>
            <ion-list>
              <ion-item>
                <ion-icon :icon="checkmarkCircleOutline" slot="start" color="success"></ion-icon>
                <ion-label>
                  <h4>Formulario de datos</h4>
                  <p>Captura nombre, apellido, latitud y longitud</p>
                </ion-label>
              </ion-item>
              
              <ion-item>
                <ion-icon :icon="checkmarkCircleOutline" slot="start" color="success"></ion-icon>
                <ion-label>
                  <h4>Mapa interactivo</h4>
                  <p>Visualización con marcador personalizado</p>
                </ion-label>
              </ion-item>
              
              <ion-item>
                <ion-icon :icon="checkmarkCircleOutline" slot="start" color="success"></ion-icon>
                <ion-label>
                  <h4>Información de ubicación</h4>
                  <p>Muestra ciudad y país automáticamente</p>
                </ion-label>
              </ion-item>
              
              <ion-item>
                <ion-icon :icon="checkmarkCircleOutline" slot="start" color="success"></ion-icon>
                <ion-label>
                  <h4>Popup informativo</h4>
                  <p>Detalles completos al hacer clic en el marcador</p>
                </ion-label>
              </ion-item>
            </ion-list>
          </ion-card-content>
        </ion-card>
        
        <!-- Información técnica -->
        <ion-card>
          <ion-card-header>
            <ion-card-title>🔧 Tecnologías Utilizadas</ion-card-title>
          </ion-card-header>
          <ion-card-content>
            <ion-list>
              <ion-item>
                <ion-icon :icon="logoVue" slot="start" color="success"></ion-icon>
                <ion-label>
                  <h4>Vue.js 3</h4>
                  <p>Framework principal con Composition API</p>
                </ion-label>
              </ion-item>
              
              <ion-item>
                <ion-icon :icon="phonePortraitOutline" slot="start" color="primary"></ion-icon>
                <ion-label>
                  <h4>Ionic 7</h4>
                  <p>Framework para desarrollo móvil híbrido</p>
                </ion-label>
              </ion-item>
              
              <ion-item>
                <ion-icon :icon="mapOutline" slot="start" color="warning"></ion-icon>
                <ion-label>
                  <h4>Leaflet</h4>
                  <p>Biblioteca de mapas interactivos</p>
                </ion-label>
              </ion-item>
              
              <ion-item>
                <ion-icon :icon="logoJavascript" slot="start" color="warning"></ion-icon>
                <ion-label>
                  <h4>TypeScript</h4>
                  <p>Lenguaje con tipado estático</p>
                </ion-label>
              </ion-item>
              
              <ion-item>
                <ion-icon :icon="globeOutline" slot="start" color="medium"></ion-icon>
                <ion-label>
                  <h4>OpenStreetMap API</h4>
                  <p>Servicio de mapas y geocodificación</p>
                </ion-label>
              </ion-item>
            </ion-list>
          </ion-card-content>
        </ion-card>
        
        <!-- Instrucciones de uso -->
        <ion-card>
          <ion-card-header>
            <ion-card-title>📋 Cómo usar la aplicación</ion-card-title>
          </ion-card-header>
          <ion-card-content>
            <div class="instrucciones">
              <div class="paso">
                <ion-badge color="primary">1</ion-badge>
                <div class="contenido-paso">
                  <h4>Ingresa tus datos</h4>
                  <p>Completa el formulario con tu nombre, apellido y coordenadas geográficas.</p>
                </div>
              </div>
              
              <div class="paso">
                <ion-badge color="primary">2</ion-badge>
                <div class="contenido-paso">
                  <h4>Ve al mapa</h4>
                  <p>Presiona "Siguiente" para visualizar tu ubicación en el mapa interactivo.</p>
                </div>
              </div>
              
              <div class="paso">
                <ion-badge color="primary">3</ion-badge>
                <div class="contenido-paso">
                  <h4>Interactúa con el marcador</h4>
                  <p>Haz clic en el marcador para ver información detallada de tu ubicación.</p>
                </div>
              </div>
            </div>
          </ion-card-content>
        </ion-card>
        
        <!-- Información del desarrollador -->
        <ion-card>
          <ion-card-header>
            <ion-card-title>👨‍💻 Información del Desarrollador/a</ion-card-title>
          </ion-card-header>
          <ion-card-content>
            <div class="info-desarrollador">
              <!-- TU FOTO PERSONAL - DESDE SRC -->
              <div class="contenedor-foto">
                <img 
                  :src="fotoLisbeth" 
                  alt="Lisbeth De Jesus"
                  class="foto-perfil"
                />
              </div>
              
              <div class="detalles-desarrollador">
                <h3>Lisbeth De Jesus Geronimo</h3>
                <p><strong>Matrícula:</strong> 20230287</p>
                <p><strong>Proyecto:</strong> Tarea 8 - Aplicación de Mapas</p>
                <p><strong>Fecha:</strong> {{ fechaActual }}</p>
                <p><strong>Tecnología:</strong> Ionic + Vue.js + Leaflet</p>
              </div>
            </div>
            
            <ion-button expand="block" @click="mostrarContacto" class="ion-margin-top">
              <ion-icon :icon="mailOutline" slot="start"></ion-icon>
              Información de Contacto
            </ion-button>
          </ion-card-content>
        </ion-card>
        
        <!-- Estadísticas de la aplicación -->
        <ion-card>
          <ion-card-header>
            <ion-card-title>📊 Estadísticas de Uso</ion-card-title>
          </ion-card-header>
          <ion-card-content>
            <div class="estadisticas">
              <div class="stat-item">
                <ion-icon :icon="personOutline" color="primary"></ion-icon>
                <div>
                  <h4>{{ contadorVisitas }}</h4>
                  <p>Visitas totales</p>
                </div>
              </div>
              
              <div class="stat-item">
                <ion-icon :icon="mapOutline" color="success"></ion-icon>
                <div>
                  <h4>{{ ubicacionesGuardadas }}</h4>
                  <p>Ubicaciones registradas</p>
                </div>
              </div>
              
              <div class="stat-item">
                <ion-icon :icon="timeOutline" color="warning"></ion-icon>
                <div>
                  <h4>{{ tiempoUso }}</h4>
                  <p>Minutos de uso</p>
                </div>
              </div>
            </div>
          </ion-card-content>
        </ion-card>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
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
  IonList,
  IonItem,
  IonLabel,
  IonIcon,
  IonButton,
  IonBadge,
  alertController
} from '@ionic/vue';
import {
  checkmarkCircleOutline,
  logoVue,
  phonePortraitOutline,
  mapOutline,
  logoJavascript,
  globeOutline,
  mailOutline,
  personOutline,
  timeOutline
} from 'ionicons/icons';

// IMPORTAR TU FOTO DESDE SRC
import fotoLisbeth from '../assets/FotoLisbeth.jpg';

const fechaActual = ref('');
const contadorVisitas = ref(0);
const ubicacionesGuardadas = ref(0);
const tiempoUso = ref(0);

onMounted(() => {
  // Configurar fecha actual
  fechaActual.value = new Date().toLocaleDateString('es-ES', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  });
  
  // Cargar estadísticas desde localStorage
  cargarEstadisticas();
  
  // Incrementar contador de visitas
  incrementarContadorVisitas();
  
  // Iniciar contador de tiempo
  iniciarContadorTiempo();
});

const cargarEstadisticas = () => {
  contadorVisitas.value = parseInt(localStorage.getItem('tarea8_visitas') || '0');
  ubicacionesGuardadas.value = parseInt(localStorage.getItem('tarea8_ubicaciones') || '0');
  tiempoUso.value = parseInt(localStorage.getItem('tarea8_tiempo') || '0');
  
  // Verificar si hay datos de usuario guardados
  const datosUsuario = sessionStorage.getItem('datosUsuarioTarea8');
  if (datosUsuario && ubicacionesGuardadas.value === 0) {
    ubicacionesGuardadas.value = 1;
    localStorage.setItem('tarea8_ubicaciones', '1');
  }
};

const incrementarContadorVisitas = () => {
  contadorVisitas.value++;
  localStorage.setItem('tarea8_visitas', contadorVisitas.value.toString());
};

const iniciarContadorTiempo = () => {
  setInterval(() => {
    tiempoUso.value++;
    localStorage.setItem('tarea8_tiempo', tiempoUso.value.toString());
  }, 60000); // Incrementar cada minuto
};

const mostrarContacto = async () => {
  const alerta = await alertController.create({
    header: '📞 Información de Contacto',
    message: `
      <div style="text-align: left;">
        <p><strong>👤 Desarrollador:</strong><br>Lisbeth De Jesus Geronimo</p>
        <p><strong>🎓 Matrícula:</strong><br>20230287</p>
        <p><strong>📧 Email:</strong><br>20230287@itla.edu.do</p>
        <p><strong>🏫 Institución:</strong><br>ITLA</p>
        <p><strong>📚 Materia:</strong><br>Desarrollo de Aplicaciones Móviles</p>
        <p><strong>📋 Proyecto:</strong><br>Tarea 8 - Aplicación de Mapas</p>
      </div>
    `,
    buttons: [
      {
        text: 'Cerrar',
        role: 'cancel'
      }
    ]
  });
  await alerta.present();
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

ion-card-title {
  color: var(--ion-color-primary);
  font-size: 1.3em;
}

.instrucciones {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.paso {
  display: flex;
  align-items: flex-start;
  gap: 16px;
}

.contenido-paso h4 {
  margin: 0 0 8px 0;
  color: var(--ion-color-dark);
  font-weight: 600;
}

.contenido-paso p {
  margin: 0;
  color: var(--ion-color-medium);
  line-height: 1.5;
}

.info-desarrollador {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 20px;
}

/* Contenedor de tu foto personal */
.contenedor-foto {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  overflow: hidden;
  border: 4px solid var(--ion-color-primary);
  box-shadow: 0 6px 20px rgba(0,0,0,0.25);
  position: relative;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.foto-perfil {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transition: transform 0.3s ease;
}

.foto-perfil:hover {
  transform: scale(1.05);
}

.detalles-desarrollador h3 {
  margin: 0 0 8px 0;
  color: var(--ion-color-primary);
  font-weight: 600;
  font-size: 1.4em;
}

.detalles-desarrollador p {
  margin: 4px 0;
  color: var(--ion-color-medium);
  font-size: 0.9em;
}

.estadisticas {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 20px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 20px;
  background: var(--ion-color-light);
  border-radius: 12px;
}

.stat-item ion-icon {
  font-size: 32px;
  margin-bottom: 12px;
}

.stat-item h4 {
  margin: 0 0 4px 0;
  font-size: 1.5em;
  font-weight: 700;
  color: var(--ion-color-dark);
}

.stat-item p {
  margin: 0;
  font-size: 0.85em;
  color: var(--ion-color-medium);
}

ion-list {
  background: transparent;
}

ion-button {
  --border-radius: 8px;
}

@media (max-width: 576px) {
  .info-desarrollador {
    flex-direction: column;
    text-align: center;
  }
  
  .estadisticas {
    grid-template-columns: 1fr;
  }
  
  .contenedor-foto {
    width: 100px;
    height: 100px;
  }
}
</style>