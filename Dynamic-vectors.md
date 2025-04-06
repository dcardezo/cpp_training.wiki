<html>
<body>
<!--StartFragment--><p><span>en <strong>C++</strong> existen <strong>vectores dinámicos</strong>, los cuales pueden cambiar de tamaño en <strong>runtime</strong> sin necesidad de manejar la memoria manualmente. Para ello, se usa la <strong>clase </strong><code>std::vector</code> de la biblioteca estándar (<code>&lt;vector&gt;</code>).</span></p><div></div><h3><strong>📌 ¿Qué es </strong><code>std::vector</code><strong>?</strong></h3><ul><li><p><span><code>std::vector</code> es una <strong>estructura de datos dinámica</strong> que almacena elementos <strong>en memoria contigua</strong>.</span></p></li><li><p><span>A diferencia de los <strong>arrays tradicionales</strong>, su tamaño <strong>puede aumentar o disminuir</strong> en tiempo de ejecución.</span></p></li><li><p><span>Internamente, cuando un vector necesita más espacio, <strong>realoca</strong> los elementos en un nuevo bloque de memoria más grande.</span></p></li></ul><div></div><h3><strong>🔹 Ejemplo de uso</strong></h3><div><div><span>cpp</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span><span>#<span>include</span> <span>&lt;iostream&gt;</span></span></span><span>
</span><span><span>#<span>include</span> <span>&lt;vector&gt;</span></span></span><span>

int main() {
    std::vector<int> numbers; // Vector vacío

    // Agregar elementos dinámicamente
    numbers.push_back(10);
    numbers.push_back(20);
    numbers.push_back(30);

    // Mostrar contenido
    for (int num : numbers) {
        std::cout << num << " ";
    }

    std::cout << "\nTamaño del vector: " << numbers.size() << std::endl;

    return 0;
}

</span></code></pre></div></div></div><p><span>✔ Aquí el vector <strong>crece dinámicamente</strong> sin necesidad de <code>malloc()</code> o <code>new</code>.</span></p><div></div><h3><strong>✅ Ventajas de </strong><code>std::vector</code><strong> sobre arrays tradicionales</strong></h3><p><span>1️⃣ <strong>Tamaño dinámico</strong> ➝ Puedes agregar o eliminar elementos sin preocuparte por la gestión manual de memoria.  
2️⃣ <strong>Fácil manejo de memoria</strong> ➝ Usa <strong>RAII</strong> (Resource Acquisition Is Initialization), evitando fugas de memoria.  
3️⃣ <strong>Acceso eficiente</strong> ➝ Sus elementos están en <strong>memoria contigua</strong>, permitiendo acceso rápido como un array.  
4️⃣ <strong>Funciones útiles</strong> ➝ Métodos como <code>.push_back()</code>, <code>.pop_back()</code>, <code>.size()</code>, <code>.insert()</code> facilitan el manejo.  
5️⃣ <strong>Compatibilidad con algoritmos STL</strong> ➝ Puedes usar <code>std::sort()</code>, <code>std::find()</code>, <code>std::reverse()</code>, etc.</span></p><div></div><h3><strong>⚠️ Consideraciones</strong></h3><ul><li><p><span>Cuando el vector necesita <strong>más espacio</strong>, puede <strong>realocar</strong> sus elementos, lo que puede afectar el rendimiento.</span></p></li><li><p><span>Para evitar múltiples realocaciones, puedes <strong>reservar memoria</strong> con <code>.reserve(capacidad)</code>.</span></p></li></ul><div><div><span>cpp</span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code><span>std::vector&lt;</span><span><span>int</span></span><span>&gt; </span><span>vec;
</span><span>vec.</span><span><span>reserve</span></span><span>(</span><span><span>100</span></span><span>); </span><span><span>// Evita realocaciones hasta alcanzar 100 elementos</span></span><span>
</span></code></pre></div></div></div><div></div><h3><strong>🔹 Comparación rápida</strong></h3><div><div>
Característica | std::vector | int arr[100]
-- | -- | --
Tamaño dinámico | ✅ Sí | ❌ No
Gestión de memoria | ✅ Automática (RAII) | ❌ Manual
Métodos avanzados | ✅ .push_back(), .size() | ❌ No
Compatible con STL | ✅ Sí | ❌ No
Rendimiento | ⚠️ Puede realocar | ✅ Fijo

</div><div></div></div><div></div><h3><strong>📌 Conclusión</strong></h3><p><span>✔ <strong>Si necesitas flexibilidad</strong>, usa <code>std::vector</code>.  
✔ <strong>Si el tamaño es fijo y conocido de antemano</strong>, usa un array estático (<code>int arr[100];</code>).  
✔ <strong>Si manejas muchos datos en tiempo de ejecución</strong>, <code>std::vector</code> es una opción <strong>más segura y eficiente</strong>.</span></p><p><span>Si quieres profundizar más en alguna característica o ver más ejemplos, dime y seguimos explorando. 🚀😃</span></p><!--EndFragment-->
</body>
</html>