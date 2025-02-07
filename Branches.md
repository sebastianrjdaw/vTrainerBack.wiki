<html><head></head><body><p>Para manejar la nomenclatura de ramas en este proyecto de forma organizada y escalable, puedes seguir un <strong>flujo de ramas basado en Git Flow</strong> con algunas convenciones adaptadas para Laravel y Angular.</p>
<hr>
<h2><strong>📌 Convención de Nombres de Ramas</strong></h2>
<h3>🔹 <strong>Rama principal (<code>main</code> o <code>master</code>)</strong></h3>
<ul>
<li>Es la versión estable del código en producción.</li>
<li>No se debe trabajar directamente en esta rama.</li>
</ul>
<h3>🔹 <strong>Rama de desarrollo (<code>develop</code>)</strong></h3>
<ul>
<li>Es la versión en desarrollo donde se integran nuevas características antes de pasar a <code>main</code>.</li>
<li>Se fusionan aquí las ramas de <strong>feature</strong>, <strong>hotfix</strong> y <strong>refactor</strong>.</li>
</ul>
<hr>
<h2><strong>📌 Tipos de Ramas y Nomenclatura</strong></h2>
<h3>1️⃣ <strong>Ramas de Características (<code>feature/</code>)</strong></h3>
<p>📌 Para desarrollar nuevas funcionalidades específicas.</p>
<pre><code class="language-bash">git checkout -b feature/nombre-claro
</code></pre>
<p>Ejemplos:</p>
<ul>
<li><code>feature/gestion-roles-permisos</code></li>
<li><code>feature/api-usuarios</code></li>
<li><code>feature/mejoras-ui-dashboard</code></li>
</ul>
<p>📌 <strong>Cuándo usarlas:</strong></p>
<ul>
<li>Cada nueva funcionalidad se desarrolla en una <strong>feature branch</strong> y luego se fusiona en <code>develop</code>.</li>
</ul>
<hr>
<h3>2️⃣ <strong>Ramas de Reestructuración o Refactorización (<code>refactor/</code>)</strong></h3>
<p>📌 Para <strong>grandes cambios en la arquitectura</strong>, optimización de código o migraciones.</p>
<pre><code class="language-bash">git checkout -b refactor/nombre-claro
</code></pre>
<p>Ejemplos:</p>
<ul>
<li><code>refactor/reorganizar-rutas</code></li>
<li><code>refactor/optimizacion-modelos</code></li>
<li><code>refactor/implementacion-spatie</code></li>
</ul>
<p>📌 <strong>Cuándo usarlas:</strong></p>
<ul>
<li>Cuando se reorganiza código, bases de datos o arquitecturas <strong>sin agregar nuevas funcionalidades</strong>.</li>
</ul>
<hr>
<h3>3️⃣ <strong>Ramas de Corrección de Errores (<code>fix/</code> y <code>hotfix/</code>)</strong></h3>
<p>📌 Para arreglos de <strong>bugs o fallos en producción</strong>.</p>
<p><strong>Para errores en desarrollo:</strong></p>
<pre><code class="language-bash">git checkout -b fix/nombre-del-bug
</code></pre>
<p>Ejemplo:</p>
<ul>
<li><code>fix/error-validacion-email</code></li>
</ul>
<p><strong>Para errores críticos en producción:</strong></p>
<pre><code class="language-bash">git checkout -b hotfix/nombre-del-problema
</code></pre>
<p>Ejemplo:</p>
<ul>
<li><code>hotfix/error-login-produccion</code></li>
</ul>
<p>📌 <strong>Cuándo usarlas:</strong></p>
<ul>
<li><code>fix/</code> → Para errores en desarrollo que no afectan producción.</li>
<li><code>hotfix/</code> → Para errores urgentes en <code>main</code> que requieren solución inmediata.</li>
</ul>
<hr>
<h2><strong>📌 Aplicando esto ahora</strong></h2>
<p>Dado que vas a hacer <strong>una gran reestructuración del proyecto</strong>, lo ideal sería crear una rama del tipo <strong><code>refactor/</code></strong>.</p>
<pre><code class="language-bash">git checkout -b refactor/reorganizacion-estructura
</code></pre>
<p>O si es específico para Spatie:</p>
<pre><code class="language-bash">git checkout -b refactor/implementacion-spatie
</code></pre>
<p>📌 <strong>Cuando termines los cambios</strong>, debes fusionarla en <code>develop</code>:</p>
<pre><code class="language-bash">git checkout develop
git merge refactor/reorganizacion-estructura
</code></pre>
<hr>
<h2><strong>🚀 Resumen de la Estrategia</strong></h2>

Tipo de Rama | Prefijo | Uso
-- | -- | --
Principal | main o master | Código estable y en producción
Desarrollo | develop | Integración de nuevas funcionalidades
Funcionalidad | feature/ | Nueva característica en el sistema
Refactorización | refactor/ | Optimización o reestructuración del código
Corrección en desarrollo | fix/ | Arreglos en desarrollo
Corrección urgente en producción | hotfix/ | Errores críticos en producción


<hr>
</p></body></html>