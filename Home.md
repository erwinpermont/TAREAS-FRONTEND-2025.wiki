Welcome to the TAREAS-FRONTEND-2025 wiki!
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lista de Tareas</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <h1>Gestor de Tareas</h1>
        <input type="text" id="nuevaTarea" placeholder="Escribe una tarea">
        <button onclick="crearTarea()">Crear Tarea</button>
        <ul id="listaTareas"></ul>
    </div>
    
    <script>
        document.addEventListener("DOMContentLoaded", function() {
            cargarTareas();
        });

        function crearTarea() {
            let input = document.getElementById("nuevaTarea");
            let texto = input.value.trim();
            if (texto === "") return;
            
            let lista = document.getElementById("listaTareas");
            let li = document.createElement("li");
            li.innerHTML = `<span onclick="tacharTarea(this)">${texto}</span>
                            <button onclick="editarTarea(this)">Editar</button>
                            <button onclick="eliminarTarea(this)">Eliminar</button>`;
            lista.appendChild(li);
            input.value = "";
            guardarTareas();
        }

        function editarTarea(boton) {
            let tarea = boton.parentNode.querySelector("span");
            let nuevoTexto = prompt("Editar tarea:", tarea.textContent);
            if (nuevoTexto !== null) {
                tarea.textContent = nuevoTexto;
                guardarTareas();
            }
        }

        function eliminarTarea(boton) {
            boton.parentNode.remove();
            guardarTareas();
        }

        function tacharTarea(tarea) {
            tarea.classList.toggle("tachado");
            guardarTareas();
        }

        function guardarTareas() {
            let tareas = [];
            document.querySelectorAll("#listaTareas li").forEach(li => {
                tareas.push({
                    texto: li.querySelector("span").textContent,
                    tachado: li.querySelector("span").classList.contains("tachado")
                });
            });
            localStorage.setItem("tareas", JSON.stringify(tareas));
        }

        function cargarTareas() {
            let tareas = JSON.parse(localStorage.getItem("tareas")) || [];
            let lista = document.getElementById("listaTareas");
            lista.innerHTML = "";
            tareas.forEach(tarea => {
                let li = document.createElement("li");
                li.innerHTML = `<span onclick="tacharTarea(this)" class="${tarea.tachado ? 'tachado' : ''}">${tarea.texto}</span>
                                <button onclick="editarTarea(this)">Editar</button>
                                <button onclick="eliminarTarea(this)">Eliminar</button>`;
                lista.appendChild(li);
            });
        }
    </script>
    
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: linear-gradient(to right, #02530d, #5f7d06, #570326);
        }
        .container {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            text-align: center;
            width: 350px;
        }
        ul {
            list-style: none;
            padding: 0;
        }
        li {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px;
            border-bottom: 1px solid #ddd;
            background: #ffebcd;
            margin: 5px 0;
            border-radius: 5px;
        }
        .tachado {
            text-decoration: line-through;
            color: rgb(134, 9, 9);
        }
        button {
            background: #4c620a;
            color: white;
            border: none;
            padding: 5px 10px;
            border-radius: 5px;
            cursor: pointer;
            transition: 0.3s;
        }
        button:hover {
            background: #104009;
        }
    </style>
</body>
</html>
