# Proyecto de Pruebas Automatizadas - Mercado Libre

Este proyecto contiene pruebas automatizadas para la web de [Mercado Libre](https://www.mercadolibre.com.pe), utilizando **Selenium WebDriver** y el patrón **Page Object Model (POM)**.  
El objetivo principal es validar el flujo de búsqueda de un producto (ejemplo: *televisor*) y comprobar que los resultados se muestran correctamente.

---

## 📂 Estructura del Proyecto

- **core/** Configuración general del proyecto (drivers, hooks, utilidades).
- **page/** Clases que representan las páginas de Mercado Libre (HomePageMercadoLibre). 
- **runner/** Clases que ejecutan los escenarios de prueba (integración con JUnit/TestNG o Cucumber). 
- **steps/** Implementación de los pasos definidos en los escenarios. 
- **stepsdefinitions/** Definiciones de pasos para Cucumber (Gherkin → código Java).

---

## 🚀 Caso de Prueba Principal

**Escenario:** Búsqueda de Productos en Mercado Libre.  
1. Ingresar a la página principal de Mercado Libre.  
2. Escribir "Televisores Led 40 pulgadas" en la barra de búsqueda.  
3. Ejecutar la búsqueda.  
4. Validar que los resultados se muestran.  
5. Verificar que el primer título de producto en la lista contenga la palabra *Televisor Inteligente*.

---

## 🛠️ Tecnologías Utilizadas

- **Java 11+** 
- **Selenium WebDriver** 
- **Cucumber** (para escenarios BDD) 
- **JUnit/TestNG** - **Maven/Gradle**

---

## ▶️ Ejecución de las Pruebas

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/Daianatk/automatizacionWebSelenium
