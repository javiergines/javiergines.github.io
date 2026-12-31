---
permalink: /index
---
```widgets
type: clock
hideSeconds: true
```
<div id="reloj-glint" style="font-family: monospace; font-size: 2rem; font-weight: bold; padding: 10px;"></div>
<div id="reloj-glint" style="font-family: monospace; font-size: 2rem; font-weight: bold; padding: 10px;"></div>

<script>
  function actualizarReloj() {
    const ahora = new Date();
    document.getElementById('reloj-glint').textContent = ahora.toLocaleTimeString('es-ES');
  }
  setInterval(actualizarReloj, 1000);
  actualizarReloj();
</script>


