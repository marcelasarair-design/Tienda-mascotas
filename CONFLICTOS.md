Documentacion de Conflicto de Fusion



Repositorio

https://github.com/marcelasarair-design/Tienda-mascotas



Ramas involucradas

\- feature/promocion-verano

\- feature/cambio-proveedor



Descripcion del conflicto

Ambas ramas modificaron la misma linea del archivo catalogo.txt (la linea del producto estrella), cada una con un cambio distinto:



\- feature/promocion-verano: cambio el precio a 19.99 dolares por oferta de verano.

\- feature/cambio-proveedor: cambio la presentacion a 20kg y el precio a 27.50 dolares por nuevo proveedor.



¿Como se genero el conflicto?

Se fusiono primero feature/promocion-verano a main sin problema. Al intentar fusionar despues feature/cambio-proveedor, Git detecto que ambas ramas modificaron la misma linea del archivo y no pudo combinarlas automaticamente, generando un CONFLICT (content) en catalogo.txt.



¿Como se resolvió?

Se edito manualmente el archivo catalogo.txt, eliminando los marcadores de conflicto y combinando ambos cambios en una sola linea final:



"Producto estrella: Alimento premium para perros, presentacion 20kg, precio 27.50 dolares (nuevo proveedor, oferta de verano)."



Se confirmo la resolucion con git add, git commit y git push.



Pull Request y revision

Se creo el Pull Request #1 "Agregar politica de envio gratis", que ademas documenta este conflicto resuelto previamente.

Enlace: https://github.com/marcelasarair-design/Tienda-mascotas/pull/1



El Pull Request fue revisado y aprobado por \[usuario de GitHub de tu companero] el \[fecha].

