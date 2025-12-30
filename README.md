# izucar-seguro.netlify.app
App para los izucarenses 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Alerta Izúcar - Ciudadanos Unidos</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        .panic-button {
            box-shadow: 0 0 20px rgba(239, 68, 68, 0.5);
            transition: transform 0.1s;
        }
        .panic-button:active { transform: scale(0.95); }
    </style>
</head>
<body class="bg-slate-900 text-white font-sans">

    <header class="p-6 text-center border-b border-slate-700 bg-slate-800">
        <h1 class="text-2xl font-bold text-orange-500">ALERTA IZÚCAR</h1>
        <p class="text-xs text-slate-400">Seguridad Ciudadana Independiente</p>
    </header>

    <main class="p-6 space-y-6">
        
        <section class="text-center">
            <button onclick="alertarEmergencia()" class="panic-button w-48 h-48 bg-red-600 rounded-full border-8 border-red-800 flex flex-col items-center justify-center mx-auto mb-4">
                <i class="fas fa-bullhorn text-5xl mb-2"></i>
                <span class="font-black text-xl">BOTÓN DE PÁNICO</span>
            </button>
            <p class="text-sm text-red-400">Presiona solo en caso de peligro real</p>
        </section>

        <div class="grid grid-cols-2 gap-4">
            <a href="https://zello.com/channels/k/tu_canal" class="bg-blue-600 p-4 rounded-xl text-center">
                <i class="fas fa-walkie-talkie text-2xl mb-2"></i>
                <p class="text-sm font-bold">Radio Zello</p>
            </a>
            <a href="tel:911" class="bg-slate-700 p-4 rounded-xl text-center border border-slate-600">
                <i class="fas fa-phone text-2xl mb-2"></i>
                <p class="text-sm font-bold">Llamar 911</p>
            </a>
        </div>

        <section class="bg-slate-800 p-4 rounded-xl border border-slate-700">
            <h2 class="font-bold mb-3"><i class="fas fa-map-marker-alt text-orange-500 mr-2"></i>Reportar Sospechoso</h2>
            <input id="loc" type="text" placeholder="Ubicación (ej. Barrio de Santiago)" class="w-full p-2 mb-2 rounded bg-slate-700 border-none text-white text-sm">
            <button onclick="enviarReporte()" class="w-full bg-orange-500 p-2 rounded font-bold">ENVIAR ALERTA GRUPAL</button>
        </section>

    </main>

    <script>
        // Función para enviar WhatsApp automático con ubicación
        function alertarEmergencia() {
            const mensaje = encodeURIComponent("🚨 ¡ALERTA DE EMERGENCIA EN IZÚCAR! Necesito ayuda inmediata. Mi ubicación aproximada: ");
            // Aquí puedes poner el link al grupo de vecinos o un número específico
            window.location.href = `https://wa.me/?text=${mensaje}`;
        }

        function enviarReporte() {
            const loc = document.getElementById('loc').value;
            if(loc) {
                const msg = encodeURIComponent(`⚠️ REPORTE CIUDADANO: Actividad sospechosa en ${loc}. Estén atentos.`);
                window.location.href = `https://wa.me/?text=${msg}`;
            } else {
                alert("Por favor pon una ubicación");
            }
        }
    </script>

</body>
</html>
