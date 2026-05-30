<template>
  <div class="restaurante-app">

    <header class="hero-header">
      <div class="hero-content">
        <h1>SABORES COLOMBIANOS</h1>
        <div class="gold-line"></div>
        <p>Disfruta de los mejores platos de Colombia</p>
      </div>
    </header>

    <nav class="category-pills">
      <button @click="filtrar('especialidades')" :class="{ active: categoriaSeleccionada === 'especialidades' }">
        🍽️ Platos Típicos
      </button>
      <button @click="filtrar('entradas')" :class="{ active: categoriaSeleccionada === 'entradas' }">
        🥣 Sopas y Cremas
      </button>
      <button @click="filtrar('bebidas')" :class="{ active: categoriaSeleccionada === 'bebidas' }">
        🥤 Bebidas Nuestras
      </button>
    </nav>

    <main class="menu-grid">
      <div v-for="p in platosFiltrados" :key="p.id" class="food-card">
        
        <button v-if="p.esNuevo" @click="prepararEliminacion(p)" class="btn-delete-corner" title="Eliminar plato">✕</button>

        <div class="food-img" :style="{ backgroundImage: `url(${p.img})` }"></div>
        <div class="food-info">
          <div class="food-header">
            <h3>{{ p.nombre }}</h3>
            <span class="price">${{ p.precio.toLocaleString() }}</span>
          </div>
          <p class="desc">{{ p.desc }}</p>

          <p class="stock-text" :class="{ 'agotado': p.stock === 0 }">
            Disponibles: {{ p.stock }}
          </p>

          <button @click="agregar(p)" class="btn-add" :disabled="p.stock === 0">
            {{ p.stock > 0 ? 'Agregar al pedido' : 'Agotado' }}
          </button>
        </div>
      </div>

      <div class="food-card add-card" @click="abrirModalAgregar">
        <div class="add-icon">+</div>
        <h3>Crear nuevo plato</h3>
      </div>
    </main>

    <button class="cart-btn" @click="toggleCarrito">
      <span>🛒</span>
      <span v-if="carrito.length > 0" class="badge">{{ carrito.length }}</span>
    </button>

    <div class="drawer" :class="{ 'open': carritoAbierto }">
      <div class="drawer-head">
        <h3>PEDIDO ACTUAL</h3>
        <button @click="toggleCarrito" class="close-btn">✕</button>
      </div>
      <div class="drawer-body">
        <div v-if="carrito.length === 0" class="empty">Tu mesa está vacía.</div>
        <div v-for="(item, i) in carrito" :key="item.id" class="item-row">
          <div class="item-info">
            <strong>{{ item.nombre }} x{{ item.cantidad }}</strong>
            <p>${{ (item.precio * item.cantidad).toLocaleString() }}</p>
          </div>
          <button @click="quitar(i)" class="del-btn">Quitar</button>
        </div>
      </div>
      <div class="drawer-foot">
        <div class="total-line">
          <span>SUBTOTAL:</span>
          <span>${{ total.toLocaleString() }}</span>
        </div>
        <button @click="abrirConfirmacion" class="btn-order">CONFIRMAR CENA</button>
      </div>
    </div>

    <div v-if="mostrarAlertaStock" class="modal-overlay-custom">
      <div class="confirm-card alert-stock">
        <div class="icon-header">🚫</div>
        <h2>Plato Agotado</h2>
        <p>{{ mensajeAlerta }}</p>
        <div class="confirm-actions">
          <button @click="mostrarAlertaStock = false" class="btn-confirm-final">ENTENDIDO</button>
        </div>
      </div>
    </div>

    <div v-if="mostrarConfirmacion" class="modal-overlay-custom">
      <div class="confirm-card">
        <div class="icon-header">🍲</div>
        <h2>¿Confirmar Pedido?</h2>
        <p>Tu orden será enviada a cocina de inmediato.</p>
        <div class="confirm-total-box">
          <span>Total a pagar:</span>
          <strong>${{ total.toLocaleString() }}</strong>
        </div>
        <div class="confirm-actions">
          <button @click="mostrarConfirmacion = false" class="btn-cancel">VOLVER</button>
          <button @click="procesarPedidoFinal" class="btn-confirm-final">¡SÍ, PEDIR!</button>
        </div>
      </div>
    </div>

    <div v-if="mostrarModalEliminar" class="modal-overlay-custom">
      <div class="confirm-card">
        <div class="icon-header" style="color: #e74c3c;">⚠️</div>
        <h2>¿Eliminar Plato?</h2>
        <p>Estás a punto de quitar <strong>"{{ platoSeleccionadoNombre }}"</strong> del menú. Esta acción no se puede deshacer.</p>
        <div class="confirm-actions" style="margin-top: 25px;">
          <button @click="cancelarEliminacion" class="btn-cancel">No, mantener</button>
          <button @click="confirmarEliminacion" class="btn-confirm-final" style="background: #e74c3c; box-shadow: none;">Sí, eliminar</button>
        </div>
      </div>
    </div>

    <div v-if="carritoAbierto || mostrarConfirmacion || mostrarAlertaStock || mostrarModalAgregar || mostrarModalEliminar" class="overlay" @click="cerrarTodo"></div>

    <div v-if="mostrarFactura" class="modal-invoice">
      <div class="ticket">
        <h3>SABORES DE MI TIERRA</h3>
        <p>San Gil, Santander</p>
        <hr>
        <div v-for="(item, index) in carrito" :key="index" class="t-row">
          <span>{{ item.nombre }} (x{{ item.cantidad }})</span>
          <span>${{ (item.precio * item.cantidad).toLocaleString() }}</span>
        </div>
        <hr>
        <div class="t-total">TOTAL FACTURADO: ${{ total.toLocaleString() }}</div>
        <p class="footer-msg">¡Buen provecho!</p>
        
        <button @click="cerrarFactura" class="btn-close-invoice no-print">NUEVO PEDIDO</button>
        <button @click="imprimirFactura" class="btn-print no-print">IMPRIMIR FACTURA</button>
      </div>
    </div>

    <div v-if="mostrarModalAgregar" class="modal-overlay-custom">
      <div class="confirm-card" style="z-index: 3001; position: relative;">
        <h2>Añadir a la carta</h2>
        <p style="margin-bottom: 15px; color: #666;">Llena los datos del nuevo producto</p>
        
        <div v-if="erroresFormulario.length > 0" class="error-box">
          <ul>
            <li v-for="(error, index) in erroresFormulario" :key="index">{{ error }}</li>
          </ul>
        </div>

        <input v-model="nuevoPlato.nombre" placeholder="Nombre del plato" type="text" class="input-form">
        <input v-model="nuevoPlato.img" placeholder="URL de la imagen (Opcional)" type="text" class="input-form">
        <input v-model="nuevoPlato.desc" placeholder="Descripción corta" type="text" class="input-form">
        <input v-model.number="nuevoPlato.precio" placeholder="Precio (número entero)" type="number" class="input-form">
        
        <div class="confirm-actions" style="margin-top: 20px;">
          <button @click="cerrarModalAgregar" class="btn-cancel">Cancelar</button>
          <button @click="guardarNuevoPlato" class="btn-confirm-final">Guardar Plato</button>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const categoriaSeleccionada = ref('especialidades')
const carrito = ref([])
const carritoAbierto = ref(false)
const mostrarFactura = ref(false)
const mostrarConfirmacion = ref(false)
const platosFiltrados = ref([])
const total = ref(0)
const mostrarAlertaStock = ref(false)
const mensajeAlerta = ref("")
const mostrarModalAgregar = ref(false)
const erroresFormulario = ref([])
const nuevoPlato = ref({ nombre: '', img: '', desc: '', precio: '' })
const mostrarModalEliminar = ref(false)
const platoAEliminarId = ref(null)
const platoSeleccionadoNombre = ref("")

const platos = ref([
  { id: 1, nombre: 'Sobrebarriga al Horno', precio: 38000, tipo: 'especialidades', desc: 'Corte tierno de res con papas y ensalada de la casa.', stock: 6, img: 'https://tse1.mm.bing.net/th/id/OIP.jru4i5p3ROewuIYKTVgViwHaFc?cb=thfc1&rs=1&pid=ImgDetMain&o=7&rm=3' },
  { id: 2, nombre: 'Trucha a la Navre', precio: 32000, tipo: 'especialidades', desc: 'Trucha fresca de la región con patacón pisao y hogao artesanal.', stock: 5, img: 'https://todocooking.com/wp-content/uploads/2016/12/Trucha-a-la-navarra-03.jpg' },
  { id: 3, nombre: 'Lomo de Cerdo en Salsa de Café', precio: 35000, tipo: 'especialidades', desc: 'Medallones de cerdo bañados en reducción de café excelso.', stock: 9, img: 'https://th.bing.com/th/id/R.582db211251e05426794e8e78d13751d?rik=CceoVZ7%2b0NiQaw&pid=ImgRaw&r=0' },
  { id: 4, nombre: 'Arroz con Pollo Gourmet', precio: 26000, tipo: 'especialidades', desc: 'Clásico colombiano acompañado de papas a la francesa y ensalada fría.', stock: 3, img: 'https://goodhealthyrecipe.com/wp-content/uploads/2019/12/Arroz-con-pollo-colombiano-y-papas-fritas-1.jpg' },
  { id: 5, nombre: 'Picada de la Montaña', precio: 45000, tipo: 'especialidades', desc: 'Chicharrón, morcilla, chorizo, papa criolla y arepa de maíz.', stock: 8, img: 'https://cdn.colombia.com/gastronomia/2016/06/21/picada-colombiana-2990.jpg' },
  { id: 6, nombre: 'Cazuela de Bagre en Leche de Coco', precio: 42000, tipo: 'especialidades', desc: 'Sabor del pacífico con arroz de coco y chips de plátano.', stock: 4, img: 'https://cdn.colombia.com/sdi/2011/07/28/mute-santandereano-507678.jpg' },
  { id: 7, nombre: 'Arepa de Chócolo Real', precio: 18000, tipo: 'especialidades', desc: 'Maíz tierno con generosa capa de queso campesino fundido.', stock: 7, img: 'https://elrinconcolombiano.com/wp-content/uploads/2023/05/arepas-de-chocolo-o-choclo-cachapa-venezolana.jpg' },
  { id: 8, nombre: 'Lengua en Salsa de la Abuela', precio: 34000, tipo: 'especialidades', desc: 'Preparación tradicional cocida a fuego lento con especias criollas.', stock: 7, img: 'https://unareceta.com/wp-content/uploads/2018/10/Receta-de-lengua-en-salsa-criolla.jpg' },
  { id: 9, nombre: 'Posta Negra Cartagenera', precio: 48000, tipo: 'especialidades', desc: 'Res marinada en salsa negra dulce con arroz de titoté.', stock: 3, img: 'https://th.bing.com/th/id/R.1c13b5e3b7da55c9c2c5fd536cdc5a4b?rik=ifOhM9x%2b0mY%2fMQ&riu=http%3a%2f%2f1.bp.blogspot.com%2f-U1szvEghsmo%2fUMaYdw46jpI%2fAAAAAAAABAs%2f3UKh1ZeEx28%2fs1600%2fDSC_0242.JPG&ehk=hVnu5tB8UziJDBq5wiD%2fK1FDA9dRXAWi9s%2b1cTyOCc0%3d&risl=&pid=ImgRaw&r=0' },
  { id: 10, nombre: 'Tamal Santandereano', precio: 22000, tipo: 'especialidades', desc: 'Relleno de pollo, cerdo y huevo, envuelto en hoja de platano.', stock: 6, img: 'https://cdn.colombia.com/gastronomia/2011/07/28/sancocho-de-gallina-1594.gif' },
  { id: 11, nombre: 'Crema de Auyama y Queso', precio: 12000, tipo: 'entradas', desc: 'Suave textura de calabaza con cubitos de queso costeño.', stock: 7, img: 'https://chefgoya.b-cdn.net/wp-content/uploads/2024/11/Receta-Crema-de-Auyama.png' },
  { id: 12, nombre: 'Sopa de Guineo Tradicional', precio: 11000, tipo: 'entradas', desc: 'Receta santandereana con plátano verde y picadillo de cilantro.', stock: 4, img: 'https://th.bing.com/th/id/R.828dcc30730c6883d7fcee0ad245ae29?rik=Uyy%2b7Z%2b1ug7JPQ&riu=http%3a%2f%2fchefedgardonoel.com%2fwp-content%2fuploads%2f2015%2f06%2fSopa-de-Guineo-Verde.jpeg&ehk=QumpDyCw84x00XssCFNeJw3BI1PQkc5AniakpHce794%3d&risl=&pid=ImgRaw&r=0' },
  { id: 13, nombre: 'Crema de Chontaduro', precio: 16000, tipo: 'entradas', desc: 'Exótico sabor del Valle del Cauca, cremosa y nutritiva.', stock: 5, img: 'https://www.unileverfoodsolutions.com.co/dam/global-ufs/mcos/NOLA/calcmenu/recipes/col-recipies/future-menus-recipies/RECETA8-CASTELL-1200X709-px.png' },
  { id: 14, nombre: 'Caldo de Costilla Levanta-Muertos', precio: 14000, tipo: 'entradas', desc: 'Tradicional para cualquier hora, con papa y carne tierna.', stock: 11, img: 'https://www.campi.com.co/wp-content/uploads/2022/11/caldo-de-costilla-campi.jpg' },
  { id: 15, nombre: 'Sopa de Patacón', precio: 12500, tipo: 'entradas', desc: 'Caldo de carne con trozos de patacón frito y verduras.', stock: 2, img: 'https://recetatipica.com/wp-content/uploads/2019/09/sopa-de-patacon.jpg' },
  { id: 16, nombre: 'Crema de Espinacas del Campo', precio: 11500, tipo: 'entradas', desc: 'Hortalizas frescas de la sabana con un toque de crema agria.', stock: 5, img: 'https://th.bing.com/th/id/R.5da984d271e68be62ababa2155ecda12?rik=%2fXWm7Zj00BlfmQ&riu=http%3a%2f%2fwww.unileverfoodsolutions.com.mx%2fdam%2fglobal-ufs%2fmcos%2fNOLA%2fcalcmenu%2frecipes%2fMX-recipes%2fIn-Development%2fFULL-CREMA-DE-ESPINACAS.png&ehk=T2z85w8t9lRqh0mmc14xQTZV0DgRhHbMXMK7hlgQ8B4%3d&risl=&pid=ImgRaw&r=0' },
  { id: 17, nombre: 'Cuchuco de Trigo con Espinazo', precio: 18000, tipo: 'entradas', desc: 'Sopa espesa boyacense, plato insignia del altiplano.', stock: 8, img: 'https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEghNc7zXZeONJbmk912bW9kaLC1QBu87HOnOQ_O48H_q7edh_KtNiEdAnlSc4O0wTh_mCv7Go74hOtFAIbg0BpJlFb-lw-ZcCBBuU5Mz_H1jbcwXVpHuuy2ThKQitQGnMOjGc2zYHBLJv-WOfC_wVidIeE7qMsiBS3v6ExwRCPt4Y4iym-_gp8uLXWDqg/s980/4.jpg' },
  { id: 18, nombre: 'Crema de Fríjoles Blancos', precio: 13000, tipo: 'entradas', desc: 'Textura sedosa con crocante de tocino por encima.', stock: 1, img: 'https://cdn0.recetasgratis.net/es/posts/5/5/0/crema_de_frijoles_57055_orig.jpg' },
  { id: 19, nombre: 'Mute Santandereano (Pequeño)', precio: 19000, tipo: 'entradas', desc: 'Sopa rica en granos, callo y carne de cerdo.', stock: 4, img: 'https://cdn.colombia.com/sdi/2011/07/28/mute-santandereano-507678.jpg' },
  { id: 20, nombre: 'Sancocho de Gallina (Taza)', precio: 15000, tipo: 'entradas', desc: 'El sabor de la leña en una presentación ligera para la cena.', stock: 13, img: 'https://cdn.colombia.com/gastronomia/2011/07/28/sancocho-de-gallina-1594.gif' },
  { id: 21, nombre: 'Canelazo Caliente', precio: 9500, tipo: 'bebidas', desc: 'Agua de panela con canela y un toque opcional de aguardiente.', stock: 6, img: 'https://tse1.mm.bing.net/th/id/OIP.F0tXrBRFqgSyQkDv1B5SjwHaHa?cb=thfc1&rs=1&pid=ImgDetMain&o=7&rm=3' },
  { id: 22, nombre: 'Avena Casera Helada', precio: 7000, tipo: 'bebidas', desc: 'Cremosa y refrescante con un toque de canela molida.', stock: 8, img: 'https://s.yimg.com/ny/api/res/1.2/OIrrJ1AW0Qyh4ZrSmLrbfw--/YXBwaWQ9aGlnaGxhbmRlcjt3PTEyMDA7aD04MDA-/https://media.zenfs.com/es/animal_gourmet_468/8501a1a159e26a75fc72d792e440d0d2' },
  { id: 23, nombre: 'Lulada Valluna', precio: 8500, tipo: 'bebidas', desc: 'Lulo troceado con hielo, limón y leche condensada.', stock: 7, img: 'https://tse1.mm.bing.net/th/id/OIP.VDtfnt46i4ci5uUhbUNohQHaEK?cb=thfc1&rs=1&pid=ImgDetMain&o=7&rm=3' },
  { id: 24, nombre: 'Refajo Especial', precio: 12000, tipo: 'bebidas', desc: 'Mezcla tradicional de cerveza y gaseosa Colombiana.', stock: 3, img: 'https://www.mycolombianrecipes.com/wp-content/uploads/2009/07/Refajo-Recipe.jpg' },
  { id: 25, nombre: 'Aguapanela con Queso', precio: 7500, tipo: 'bebidas', desc: 'Servida muy caliente con una tajada de queso doble crema.', stock: 4, img: 'https://www.lamazorcatierna.com/wp-content/uploads/2023/07/AGUAPANELA-CON-QUESO.jpg' },
  { id: 26, nombre: 'Jugo de Guanábana en Leche', precio: 8000, tipo: 'bebidas', desc: 'Fruta fresca batida para una textura suave.', stock: 5, img: 'https://wapa.cronosmedia.glr.pe/migration/imagen/2019/09/27/noticia-1569595441-batidos-de-guanabana.png' },
  { id: 27, nombre: 'Café Campesino (Tinto)', precio: 4000, tipo: 'bebidas', desc: 'Endulzado con panela y aroma de clavo.', stock: 11, img: 'https://cafekarmesi.com/wp-content/uploads/2020/01/Cafe-Campesino.png' },
  { id: 28, nombre: 'Sorbet de Curuba', precio: 8500, tipo: 'bebidas', desc: 'Bebida espumosa de fruta típica andina.', stock: 14, img: 'https://misrecetascolombia.com/wp-content/uploads/2021/03/Sorbete-de-Curuba.jpg' },
  { id: 29, nombre: 'Gaseosa Colombiana Helada', precio: 5000, tipo: 'bebidas', desc: 'La nuestra, servida en vaso de cristal con hielo.', stock: 20, img: 'https://www.megachuzo.com/wp-content/uploads/2022/01/colombian-sodas-300x300.jpg' },
  { id: 30, nombre: 'Masato de Arroz', precio: 6500, tipo: 'bebidas', desc: 'Bebida fermentada artesanal con aroma de canela.', stock: 10, img: 'https://tse3.mm.bing.net/th/id/OIP.h7RC8IN9i5EYnEFFXavb6wHaEK?cb=thfc1&rs=1&pid=ImgDetMain&o=7&rm=3' }
]);

const imprimirFactura = () => { window.print() }

const filtrar = (categoria) => {
  categoriaSeleccionada.value = categoria;
  const temporal = [];
  for (let i = 0; i < platos.value.length; i++) {
    if (platos.value[i].tipo === categoria) {
      temporal.push(platos.value[i])
    }
  }
  platosFiltrados.value = temporal
}

const calcularTotal = () => {
  let suma = 0;
  for (let i = 0; i < carrito.value.length; i++) {
    suma = suma + (carrito.value[i].precio * carrito.value[i].cantidad);
  }
  total.value = parseInt(suma); 
};

const agregar = (p) => {
  if (p.stock > 0) {
    const itemEnCarrito = carrito.value.find(item => item.id === p.id);
    if (itemEnCarrito) {
      itemEnCarrito.cantidad++;
    } else {
      carrito.value.push({ ...p, cantidad: 1 });
    }
    p.stock--;
    calcularTotal();
  } else {
    mensajeAlerta.value = `¡Lo sentimos! El plato "${p.nombre}" se ha agotado.`;
    mostrarAlertaStock.value = true;
  }
};

const quitar = (idx) => {
  const item = carrito.value[idx];
  const platoOriginal = platos.value.find(p => p.id === item.id);

  if (item.cantidad > 1) {
    item.cantidad--; 
  } else {
    carrito.value.splice(idx, 1); 
  }

  if (platoOriginal) {
    platoOriginal.stock++; 
  }
  calcularTotal();
};

const toggleCarrito = () => { carritoAbierto.value = !carritoAbierto.value; }

const abrirConfirmacion = () => {
  if (carrito.value.length === 0) return alert("Por favor, seleccione su cena típica.")
  mostrarConfirmacion.value = true
};

const procesarPedidoFinal = () => {
  mostrarConfirmacion.value = false
  mostrarFactura.value = true
  carritoAbierto.value = false
}

const cerrarFactura = () => {
  mostrarFactura.value = false
  carrito.value = []
  total.value = 0
}

const abrirModalAgregar = () => {
  nuevoPlato.value = { nombre: '', img: '', desc: '', precio: '' };
  erroresFormulario.value = [];
  mostrarModalAgregar.value = true;
};

const cerrarModalAgregar = () => {
  mostrarModalAgregar.value = false;
  erroresFormulario.value = [];
};

const guardarNuevoPlato = () => {
  erroresFormulario.value = [];

  if (!nuevoPlato.value.nombre || nuevoPlato.value.nombre.trim().length < 3) {
    erroresFormulario.value.push("El nombre debe tener al menos 3 caracteres.");
  }
  if (!nuevoPlato.value.desc || nuevoPlato.value.desc.trim().length < 10) {
    erroresFormulario.value.push("Agrega una descripción más detallada (mínimo 10 caracteres).");
  }
  if (!nuevoPlato.value.precio || nuevoPlato.value.precio <= 0) {
    erroresFormulario.value.push("El precio debe ser mayor a 0.");
  }
  if (!Number.isInteger(Number(nuevoPlato.value.precio))) {
    erroresFormulario.value.push("El precio debe ser un número entero (sin decimales).");
  }

  if (erroresFormulario.value.length > 0) return;

  const nuevoId = platos.value.length > 0 ? Math.max(...platos.value.map(p => p.id)) + 1 : 1;

  platos.value.push({
    id: nuevoId,
    nombre: nuevoPlato.value.nombre,
    img: nuevoPlato.value.img || 'https://via.placeholder.com/300x200?text=Plato+Nuevo', 
    desc: nuevoPlato.value.desc,
    precio: parseInt(nuevoPlato.value.precio), 
    tipo: categoriaSeleccionada.value, 
    stock: 10,
    esNuevo: true 
  });

  filtrar(categoriaSeleccionada.value);
  cerrarModalAgregar();
};

const prepararEliminacion = (plato) => {
  platoAEliminarId.value = plato.id;
  platoSeleccionadoNombre.value = plato.nombre;
  mostrarModalEliminar.value = true;
};

const cancelarEliminacion = () => {
  mostrarModalEliminar.value = false;
  platoAEliminarId.value = null;
};

const confirmarEliminacion = () => {
  if (platoAEliminarId.value !== null) {
    platos.value = platos.value.filter(plato => plato.id !== platoAEliminarId.value);
    carrito.value = carrito.value.filter(item => item.id !== platoAEliminarId.value);
    
    calcularTotal();
    filtrar(categoriaSeleccionada.value);
  }
  cancelarEliminacion();
};


const cerrarTodo = () => {
  carritoAbierto.value = false
  mostrarConfirmacion.value = false
  mostrarAlertaStock.value = false
  mostrarModalAgregar.value = false
  mostrarModalEliminar.value = false
}

onMounted(() => {
  filtrar('especialidades')
})
</script>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', Roboto, sans-serif;
  background: #fcfbf8;
  color: #333;
}

.hero-header {
  height: 350px;
  background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1594041680534-e8c8cdebd659?w=1000');
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: white;
}

.hero-content h1 {
  font-size: 3.5rem;
  letter-spacing: 5px;
  font-family: 'Georgia', serif;
  margin: 0;
}

.gold-line {
  width: 60px;
  height: 3px;
  background: #d4af37;
  margin: 20px auto;
}

.category-pills {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-top: -28px;
  position: relative;
  z-index: 5;
}

.category-pills button {
  padding: 15px 30px;
  border-radius: 50px;
  border: none;
  background: white;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
  cursor: pointer;
  font-weight: bold;
  color: #444;
  transition: 0.3s;
}

.category-pills button.active {
  background: #333;
  color: #d4af37;
  transform: translateY(-3px);
}

.menu-grid {
  max-width: 1200px;
  margin: 60px auto;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 30px;
  padding: 20px;
}

.food-card {
  position: relative; 
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
  border: 1px solid #f0f0f0;
  transition: 0.3s;
}

.food-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
}

.btn-delete-corner {
  position: absolute;
  top: 15px;
  left: 15px;
  background: #e74c3c;
  color: white;
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  font-weight: bold;
  font-size: 1rem;
  cursor: pointer;
  z-index: 10;
  box-shadow: 0 4px 10px rgba(231, 76, 60, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.2s, background 0.2s;
}

.btn-delete-corner:hover {
  transform: scale(1.15);
  background: #c0392b;
}

.food-img {
  height: 200px;
  background-size: cover;
  background-position: center;
}

.food-info {
  padding: 25px;
}

.food-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.food-header h3 {
  margin: 0;
  font-size: 1.2rem;
}

.error-box {
  background: #fde8e8;
  border-left: 4px solid #e74c3c;
  padding: 10px 15px;
  margin-bottom: 15px;
  border-radius: 4px;
  text-align: left;
}

.error-box ul {
  margin: 0;
  padding-left: 15px;
  color: #c0392b;
  font-size: 0.9rem;
}

.error-box li {
  margin-bottom: 5px;
}

.price {
  color: #d4af37;
  font-weight: bold;
  font-size: 1.1rem;
}

.desc {
  font-size: 0.85rem;
  color: #777;
  margin-bottom: 25px;
  height: 40px;
  line-height: 1.4;
}

.btn-add {
  width: 100%;
  background: #333;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 10px;
  cursor: pointer;
  font-size: 0.8rem;
  font-weight: bold;
  letter-spacing: 1px;
}

.btn-add:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.add-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border: 3px dashed #ccc;
  background: transparent;
  cursor: pointer;
  min-height: 380px; 
  color: #999;
  box-shadow: none;
}

.add-card:hover {
  border-color: #d4af37;
  color: #d4af37;
  background: #fdfbf8;
  transform: translateY(-5px);
}

.add-icon {
  font-size: 5rem;
  margin-bottom: 10px;
  font-weight: 300;
}

.input-form {
  width: 100%;
  padding: 12px 15px;
  margin-bottom: 12px;
  border: 1.5px solid #eee;
  border-radius: 8px;
  font-size: 1rem;
  font-family: inherit;
  box-sizing: border-box; 
  transition: border-color 0.3s;
}

.input-form:focus {
  outline: none;
  border-color: #d4af37;
}

.drawer {
  position: fixed;
  top: 0;
  right: -420px;
  width: 380px;
  height: 100%;
  background: white;
  z-index: 1000;
  transition: 0.4s ease-in-out;
  display: flex;
  flex-direction: column;
  box-shadow: -10px 0 30px rgba(0, 0, 0, 0.1);
}

.drawer.open {
  right: 0;
}

.drawer-head {
  padding: 30px;
  background: #333;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.close-btn {
  background: none;
  border: none;
  color: white;
  font-size: 1.5rem;
  cursor: pointer;
}

.drawer-body {
  flex: 1;
  padding: 30px;
  overflow-y: auto;
}

.item-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  border-bottom: 1px solid #f5f5f5;
  padding-bottom: 15px;
}

.item-info p {
  margin: 5px 0 0;
  color: #d4af37;
  font-weight: bold;
}

.del-btn {
  color: #ff4d4d;
  background: none;
  border: none;
  cursor: pointer;
  font-size: 0.8rem;
  font-weight: bold;
}

.drawer-foot {
  padding: 30px;
  border-top: 2px solid #eee;
  background: #fafafa;
}

.total-line {
  display: flex;
  justify-content: space-between;
  font-weight: 900;
  font-size: 1.5rem;
  margin-bottom: 25px;
}

.btn-order {
  width: 100%;
  background: #d4af37;
  color: white;
  border: none;
  padding: 18px;
  border-radius: 12px;
  font-weight: bold;
  cursor: pointer;
  font-size: 1rem;
}

.cart-btn {
  position: fixed;
  bottom: 20px;
  right: 20px;
  width: 65px;
  height: 65px;
  border-radius: 50%;
  background: #d4af37;
  border: none;
  font-size: 1.5rem;
  color: white;
  cursor: pointer;
  z-index: 9999; 
  box-shadow: 0 10px 30px rgba(212, 175, 55, 0.4);
}

.badge {
  position: absolute;
  top: 5px;
  right: 5px;
  background: #333;
  font-size: 0.8rem;
  width: 25px;
  height: 25px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid white;
}

.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 900;
  backdrop-filter: blur(3px);
}

.modal-invoice {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
}

.ticket {
  background: white;
  padding: 40px;
  width: 350px;
  text-align: center;
  font-family: 'Courier New', Courier, monospace;
}

.t-row {
  display: flex;
  justify-content: space-between;
  margin: 8px 0;
  font-size: 0.9rem;
}

.t-total {
  font-weight: bold;
  margin: 25px 0;
  font-size: 1.3rem;
  border-top: 2px solid #000;
  padding-top: 10px;
}

.footer-msg {
  font-style: italic;
  color: #666;
}

.btn-close-invoice {
  width: 100%;
  background: #000;
  color: #fff;
  border: none;
  padding: 12px;
  margin-top: 20px;
  cursor: pointer;
}

.modal-overlay-custom {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 3000;
  backdrop-filter: blur(4px);
}

.confirm-card {
  background: white;
  width: 90%;
  max-width: 400px;
  padding: 40px;
  border-radius: 30px;
  text-align: center;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: modalIn 0.3s ease-out;
}

.icon-header {
  font-size: 4rem;
  margin-bottom: 20px;
}

.confirm-total-box {
  background: #fdfbf8;
  padding: 20px;
  border-radius: 15px;
  border: 2px dashed #d4af37;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 25px 0;
}

.confirm-total-box strong {
  font-size: 1.4rem;
  color: #d4af37;
}

.confirm-actions {
  display: flex;
  gap: 15px;
}

.btn-cancel {
  flex: 1;
  background: #f0f0f0;
  border: none;
  padding: 15px;
  border-radius: 12px;
  font-weight: bold;
  cursor: pointer;
}

.btn-confirm-final {
  flex: 2;
  background: #d4af37;
  color: white;
  border: none;
  padding: 15px;
  border-radius: 12px;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s;
}

.btn-confirm-final:hover {
  transform: scale(1.05);
  background: #c2a032;
}

.stock-text {
  color: #2ecc71;
  font-size: 0.9rem;
  font-weight: bold;
  margin-bottom: 10px;
}

.stock-text.agotado {
  color: #e74c3c;
}

@keyframes modalIn {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

.btn-print {
  width: 100%;
  background: #333;
  color: #fff;
  border: none;
  padding: 12px;
  margin-top: 10px; 
  cursor: pointer;
  font-weight: bold;
}

@media (max-width: 768px){
  .hero-header{ height: 250px; }
  .hero-content h1{ font-size: 2.2rem; letter-spacing: 2px; }
  .drawer{ width: 100%; right: -100%; }
  .menu-grid{ grid-template-columns: 1fr; margin: 30px auto; }
}

@media (max-width: 500px){
  .category-pills {
    display: flex;
    overflow-x: auto;
    white-space: nowrap;
    padding: 10px;
    justify-content: flex-start;
  }
  .category-pills button{ flex-shrink: 0; }
}

@media print {
  body * { visibility: hidden; }
  .modal-invoice, .modal-invoice * { visibility: visible; }
  .no-print { display: none !important; }
  .modal-invoice { position: absolute; left: 0; top: 0; }
}
</style>