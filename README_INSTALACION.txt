================================================================================
PORTAL WEB MUONLINE SEASON 6 EPISODIO 3 (PHP 8.5 + SQL SERVER 2019)
================================================================================

1. ESTRUCTURA DEL PROYECTO
   - config.php                 -> Configuración de SQL Server 2019, rates, Binance,
                                   mapeo de tablas y claves de administrador ($ADMIN_CONFIG).
   - index.php                  -> Página principal con estética Dark Royal Blue.
   - admin_noticias.php         -> Panel Administrador de Noticias (Crear, Editar, Eliminar).
   - includes/db.php            -> Conexión PDO_SQLSRV y consultas de Rankings/Noticias.
   - api/auth.php               -> Inicio de sesión y registro en MEMB_INFO.
   - api/chat.php               -> Chat global en tiempo real (Plaza de Lorencia).
   - api/news_admin.php         -> Backend AJAX para publicar/editar/borrar noticias.
   - database/portal_tables.sql -> Script SQL para crear WEB_NEWS y WEB_CHAT en MuOnline.
   - assets/css/style.css       -> Estilos visuales completos.
   - assets/js/app.js           -> Lógica AJAX para login, registro, chat y Binance.

2. ACCESO AL GESTOR DE NOTICIAS (admin_noticias.php)
   - Puedes entrar desde el botón "Admin Noticias" en la barra superior o entrando a:
     http://127.0.0.1/TU_CARPETA/admin_noticias.php
   - Formas de acceso configuradas en `config.php` (`$ADMIN_CONFIG`):
     a) Iniciando sesión con una cuenta incluida en `admin_accounts` (por defecto: `admin` o `GameMaster`).
     b) Ingresando la clave maestra (`master_key`, por defecto: `AdminMu2026*`).
