[English](Type-corrector) · **Español**

# Corrector de tipos

Pestaña **Corrector de tipos** de [[Vocabulario]] (solo administradores del brain). Reclasifica **entidades que quedaron con un tipo genérico** (Object, Organization, Location…) y que en realidad son otra cosa.

## Por qué existe
Graphiti no cambia el tipo de las entidades ya existentes. Si una aplicación se clasificó una vez como «Organization» (error típico), se queda así para siempre, aunque la ontología mejore. El corrector pone al **decisor** a revisar cada entidad, con los tipos de la ontología como opciones, y propone el correcto. **Tú apruebas** y el cambio es **reversible**.

## Requisitos
- Una **ontología** aplicada al brain (si no, verás un aviso: [[Ontología]]).
- Un **decisor** configurado ([[Proveedores de IA]]).

## Cómo usarlo
1. En **Entidades a analizar** indica cuántas revisar (1–1000) y pulsa **Analizar**. Se lanza un trabajo en segundo plano (ver [[Trabajos]]); si falla, se muestra el último error.
2. Cuando termine, filtra por **Estado**:
   | Estado | Qué hay |
   |---|---|
   | **Propuestos** | El decisor propone un tipo con confianza suficiente |
   | **Dudosas** | Nombres que no parecen una entidad concreta (rutas, opciones, frases, versiones…). No tiene sentido darles tipo; puedes descartarlas |
   | **Sin tipo adecuado** | Ningún tipo de la ontología encaja. Si hay muchas de una misma clase, **falta un tipo en la ontología** |
   | **Aplicados** | Ya corregidos |
   | **Rechazados** | Los que descartaste |
   | **Ya correctos** | El decisor confirma el tipo actual |
3. Ajusta **Confianza mínima** con el deslizador para ver solo las propuestas más seguras.
4. **Selecciona** las que quieras (hay «seleccionar todo») y **Aplica** o **Rechaza**.
5. Si te equivocas, **Deshacer** revierte lo aplicado.

## Consejos
- Empieza con lotes pequeños (50–100) y confianza alta (0,9) para fiarte del criterio del decisor; baja el umbral poco a poco.
- Revisa «Sin tipo adecuado»: es la mejor pista de qué tipos añadir a la ontología.
- Si pasas muchas «Dudosas», es señal de que el ingestor está creando entidades de baja calidad: mejora las instrucciones de extracción.
