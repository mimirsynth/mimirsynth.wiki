[English](Quick-start) · **Español**

# Guía rápida

De cero a tener una memoria funcionando, en unos 15 minutos. Los detalles de cada paso están en las páginas enlazadas.

**Necesitas:** Docker con Compose v2, y acceso a un servicio de modelos compatible con OpenAI (para embeddings y para un LLM). Si no tienes ninguno, [Ollama](https://ollama.com) en local sirve para los embeddings.

## 1. Arranca la aplicación
```bash
mkdir mimirsynth && cd mimirsynth
curl -fsSLO https://github.com/MimirSynth/mimirsynth/releases/latest/download/docker-compose.yml
curl -fsSL https://github.com/MimirSynth/mimirsynth/releases/latest/download/env.example -o .env
# edita .env: define POSTGRES_PASSWORD y MIMIRSYNTH_SESSION_SECRET (openssl rand -hex 32)
docker compose --profile bundled up -d
```
Abre `http://localhost:8000`. Más detalle en [[Instalación]].

## 2. Crea tu cuenta de administrador
La primera vez la pantalla pide un **código de instalación** que sale en el registro del servidor:
```bash
docker compose logs mimirsynth | grep -A3 "PRIMER ARRANQUE"
```
Pégalo, escribe tu nombre, email y una contraseña de al menos 12 caracteres. Ya estás dentro como administrador de la instancia.

## 3. Configura los modelos de IA
En **Administración → Modelo LLM** añade un motor: endpoint (URL base), clave, modelo. Pulsa «Probar» y márcalo como «Por defecto». Repite en **Embeddings** (p. ej. `nomic-embed-text`, 768 dimensiones). Ver [[Proveedores de IA]].

> **Importante:** el modelo de embeddings no se puede cambiar después de indexar contenido: los vectores guardados dependen de él. Elige bien al principio.

## 4. Crea un brain
En **Administración → Acceso al brain → Crear brain** ponle nombre y, si quieres, aplica un **paquete de ontología** en *Vocabulario → Ontología*. Ver [[Administrar brains y miembros]].

## 5. Mete tu primera memoria
Ve a **Propuestas → nueva propuesta**: escribe un título y un texto con un dato concreto, con nombres y fechas exactas («El 12 de octubre migramos la base de datos de producción al servidor db02»). Como administrador se aprueba al enviarla y empieza a ingerirse (verás el progreso en **Trabajos**). Cuando termine, mira **Hechos**, **Diario** y **Grafo**.

## 6. Pregúntale algo
En **Preguntar** escribe «¿dónde está la base de datos de producción?». Verás los hechos, los fragmentos de los textos originales y el bloque de contexto que recibiría un agente. Ver [[Preguntar]].

## 7. Conecta tu agente
Crea un token en **Mi cuenta → Tokens de API** (rol *colaborador* para agentes) y sigue [[Conectar agentes]]. Para Claude Code hay un hook listo: [[Integración con Claude Code]].

## 8. (Opcional) Documentos, usuarios y correo
- Sube ficheros o conecta una carpeta o wiki en **Conocimiento** ([[Conocimiento]], [[Memoria documental]]).
- Invita a más personas en **Administración → Usuarios** ([[Administrar usuarios]]); configura el correo SMTP para que reciban la invitación ([[Correo SMTP]]).
- Exige el doble factor ([[Seguridad y doble factor]]).
