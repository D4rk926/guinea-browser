import sys
import json
import os
from PyQt6.QtWidgets import (
    QApplication, QMainWindow, QToolBar, QLineEdit, QWidget, 
    QVBoxLayout, QHBoxLayout, QStatusBar, QProgressBar, QMenu,
    QLabel, QPushButton, QGroupBox, QRadioButton, QCheckBox,
    QComboBox, QScrollArea, QSlider, QFileDialog, 
    QDialog, QTextEdit, QMessageBox, QInputDialog, QListWidget, QListWidgetItem
)
from PyQt6.QtWebEngineWidgets import QWebEngineView
from PyQt6.QtWebEngineCore import QWebEngineDownloadRequest # Új: Letöltéskezeléshez
from PyQt6.QtCore import (
    QUrl, Qt, QSize, QPropertyAnimation, QEasingCurve, QDir,
    QLocale
)
from PyQt6.QtGui import QAction, QFont, QColor, QKeySequence

# --- Globális Konfiguráció és Lokalizáció ---

SETTINGS_FILE = "browser_settings.json"
BOOKMARKS_FILE = "bookmarks.json"
SHORTCUTS_FILE = "shortcuts.json" # ÚJ: Parancsikonok tárolása

BASE_FONT = "Verdana" 
BASE_FONT_FALLBACK = "Tahoma"

# Unicode Karakter Ikonok
ICONS = {
    "back": "⟵",       
    "forward": "⟶",    
    "reload": "⟳",     
    "home": "🐹",       
    "settings": "⚙️",  
    "toolhub": "🔧",   
    "bookmark_add": "★", 
    "exit": "❌",     
    "shortcut": "⚡", # ÚJ
    "help": "❓" # ÚJ
}

# Kiterjesztett Lokalizációs Szótárak - V10.8
LOCALE = {
    "hu": {
        "title": "Cuki Böngi V10.8 :3", "file": "Fájl", "view": "Nézet", "tools": "Eszközök", "toolhub": "Eszközközpont", "bookmarks_menu": "Könyvjelzők", "exit": "Kilépés",
        "theme": "Téma", "light_mode": "Világos mód ☀️", "dark_mode": "Sötét mód 🌙",
        "settings": "Beállítások...", "language": "Nyelv", "add_bookmark": "Könyvjelző hozzáadása",
        "search_placeholder": "Keresés a Google-ben...", "url_placeholder": "Írd ide az URL-t (pl. example.com)",
        # KIVÉVE A ZÁRÓJELES SHORTCUTOKAT!
        "back": f"{ICONS['back']} Vissza", "forward": f"{ICONS['forward']} Előre", "reload": f"{ICONS['reload']} Frissít", "home": f"{ICONS['home']} Kezdőlap",
        "status_ready": "Kész! :3", "status_error": "Betöltési hiba! 😱",
        "settings_title": f"{ICONS['home']} Beállítások :3", "settings_back": f"{ICONS['back']} Vissza a böngészéshez",
        "toolhub_title": f"{ICONS['toolhub']} Eszközközpont (ToolHub) {ICONS['home']}", "toolhub_back": f"{ICONS['back']} Vissza a böngészéshez",
        "help": f"{ICONS['help']} Súgó", "shortcuts_menu": f"{ICONS['shortcut']} Parancsikonok", # ÚJ
        
        # Súgó Tartalom
        "help_title": "A Cuki Böngészőről V10.8", 
        "help_content": "### Üdv a Cuki Böngészőben! (V10.8)\n\nEz az alkalmazás a **PyQt6** és a **QtWebEngine** alapjaira épül. Főbb jellemzők:\n\n* **Témák és Lokalizáció:** Világos/Sötét téma és többnyelvű támogatás.\n* **Testreszabás:** Egyedi billentyűparancsok a kedvenc weboldalakhoz (lásd: Parancsikonok menü).\n* **Eszközök:** Beépített (szimulált) AdBlocker és követésblokkoló a ToolHub-ban.\n\n**Alapértelmezett Billentyűparancsok:**\n* Vissza: `Ctrl + Bal Nyíl`\n* Előre: `Ctrl + Jobb Nyíl`\n* Frissít: `F5`\n* Kezdőlap: `Ctrl + Home`\n* Beállítások: `Ctrl + Shift + S`\n* Könyvjelző hozzáadása: `Ctrl + D`\n* Kilépés: `Ctrl + Q`\n\nKöszönjük, hogy minket választottál! 💖",
        "shortcut_name": "Név:", "shortcut_url": "URL:", "shortcut_key": "Billentyűparancs (pl. F2, Ctrl+1):",
        "add_shortcut_q": "Új Parancsikon", "shortcut_added": "Parancsikon hozzáadva: {name}",
        "status_settings_saved": "Beállítások mentve.", "status_bookmark_added": "Könyvjelző hozzáadva!",
        "theme_group": "Téma beállítások", "general_group": "Általános beállítások", "home_url_label": "Kezdőlap URL-je:", 
        "save_button": "Mentés", "lang_group": "Nyelv beállítások", "lang_label": "Nyelv kiválasztása:",
        "feat_group": "Adatvédelem és Biztonság", "pass_save_check": "Jelszókezelő engedélyezése (Szimulált)",
        "http_block_check": "Nem biztonságos HTTP blokkolása", "cookies_check": "Sütik engedélyezése",
        "appearance_group": "Megjelenés", "font_size_label": "Alap betűméret (px):", "window_size_label": "Kezdő ablakméret (SzxM):",
        "web_group": "Webes Funkciók", "js_check": "JavaScript engedélyezése",
        "download_group": "Letöltések", "download_path_label": "Letöltési mappa:", "browse_button": "Tallózás",
        "status_theme_change": "Téma váltva: {theme} mód.", "status_lang_change": "Nyelv váltva: {lang}.",
        "tool_adblocker": "AdBlocker 🛡️", "tool_adblocker_desc": "Reklámok blokkolása a gyorsabb böngészésért.",
        "tool_cookiecleaner": "Cookie Cleaner 🍪", "tool_cookiecleaner_desc": "A sütik automatikus törlése bezáráskor.",
        "tool_trackerblocker": "Tracker Blocker 🕵️", "tool_trackerblocker_desc": "Online követés blokkolása a magánszféráért.",
        "tool_enable": "Engedélyezés", "tool_disable": "Tiltás",
    },
    "en": { # Alapértelmezett nyelv
        "title": "Cute Browser V10.8 :3", "file": "File", "view": "View", "tools": "Tools", "toolhub": "ToolHub", "bookmarks_menu": "Bookmarks", "exit": "Exit",
        "theme": "Theme", "light_mode": "Light Mode ☀️", "dark_mode": "Dark Mode 🌙",
        "settings": "Settings...", "language": "Language", "add_bookmark": "Add Bookmark",
        "search_placeholder": "Search on Google...", "url_placeholder": "Enter URL here (e.g. example.com)",
        "back": f"{ICONS['back']} Back", "forward": f"{ICONS['forward']} Forward", "reload": f"{ICONS['reload']} Reload", "home": f"{ICONS['home']} Home",
        "status_ready": "Ready! :3", "status_error": "Loading error! 😱",
        "settings_title": f"{ICONS['home']} Settings :3", "settings_back": f"{ICONS['back']} Back to Browsing",
        "toolhub_title": f"{ICONS['toolhub']} ToolHub {ICONS['home']}", "toolhub_back": f"{ICONS['back']} Back to Browsing",
        "help": f"{ICONS['help']} Help", "shortcuts_menu": f"{ICONS['shortcut']} Shortcuts",
        
        "help_title": "About Cute Browser V10.8",
        "help_content": "### Welcome to Cute Browser! (V10.8)\n\nThis application is built on **PyQt6** and **QtWebEngine**. Key features include:\n\n* **Themes and Localization:** Supports Light/Dark themes and multiple languages.\n* **Customization:** Assign custom keyboard shortcuts to your favorite websites (see Shortcuts menu).\n* **Tools:** Built-in (simulated) AdBlocker and tracker blocking in the ToolHub.\n\n**Default Keyboard Shortcuts:**\n* Back: `Ctrl + Left Arrow`\n* Forward: `Ctrl + Right Arrow`\n* Reload: `F5`\n* Home: `Ctrl + Home`\n* Settings: `Ctrl + Shift + S`\n* Add Bookmark: `Ctrl + D`\n* Exit: `Ctrl + Q`\n\nThank you for choosing us! 💖",
        "shortcut_name": "Name:", "shortcut_url": "URL:", "shortcut_key": "Hotkey (e.g. F2, Ctrl+1):",
        "add_shortcut_q": "New Shortcut", "shortcut_added": "Shortcut added: {name}",
        "status_settings_saved": "Settings saved.", "status_bookmark_added": "Bookmark Added!",
        "theme_group": "Theme Settings", "general_group": "General Settings", "home_url_label": "Homepage URL:", 
        "save_button": "Save", "lang_group": "Language Settings", "lang_label": "Select Language:",
        "feat_group": "Privacy and Security", "pass_save_check": "Enable Password Manager (Simulated)",
        "http_block_check": "Block Insecure HTTP", "cookies_check": "Allow Cookies",
        "appearance_group": "Appearance", "font_size_label": "Base Font Size (px):", "window_size_label": "Startup Window Size (WxH):",
        "web_group": "Web Features", "js_check": "Enable JavaScript",
        "download_group": "Downloads", "download_path_label": "Download Folder:", "browse_button": "Browse",
        "status_theme_change": "Theme switched to: {theme} mode.", "status_lang_change": "Language switched to: {lang}.",
        "tool_adblocker": "AdBlocker 🛡️", "tool_adblocker_desc": "Blocks ads for faster browsing.",
        "tool_cookiecleaner": "Cookie Cleaner 🍪", "tool_cookiecleaner_desc": "Automatically clears cookies on exit.",
        "tool_trackerblocker": "Tracker Blocker 🕵️", "tool_trackerblocker_desc": "Blocks online tracking for privacy.",
        "tool_enable": "Enable", "tool_disable": "Disable",
    },
    "de": {"title": "Süßer Browser V10.8 :3", "file": "Datei", "view": "Ansicht", "tools": "Werkzeuge", "bookmarks_menu": "Lesezeichen", "exit": "Beenden", "back": f"{ICONS['back']} Zurück", "forward": f"{ICONS['forward']} Vorwärts", "reload": f"{ICONS['reload']} Neu laden", "home": f"{ICONS['home']} Startseite", "settings": "Einstellungen...", "help": "Hilfe", "shortcuts_menu": f"{ICONS['shortcut']} Tastenkürzel", "help_title": "Über Süßer Browser V10.8", "help_content": "Helfen Sie mir", "status_settings_saved": "Einstellungen gespeichert.", "status_bookmark_added": "Lesezeichen hinzugefügt!", "status_theme_change": "Thema gewechselt: {theme} Modus.", "status_lang_change": "Sprache gewechselt: {lang}.", "status_ready": "Bereit! :3", "status_error": "Ladefehler! 😱", "search_placeholder": "Suche bei Google...", "url_placeholder": "Geben Sie die URL hier ein (z.B. example.com)", "theme": "Thema", "light_mode": "Hellmodus ☀️", "dark_mode": "Dunkelmodus 🌙", "add_bookmark": "Lesezeichen hinzufügen", "toolhub": "ToolHub", "settings_title": "Einstellungen", "settings_back": "Zurück zum Browsen", "toolhub_title": "ToolHub", "toolhub_back": "Zurück zum Browsen", "save_button": "Speichern", "tool_enable": "Aktivieren", "tool_disable": "Deaktivieren", "shortcut_name": "Name:", "shortcut_url": "URL:", "shortcut_key": "Tastenkürzel (z.B. F2, Strg+1):", "add_shortcut_q": "Neues Tastenkürzel", "shortcut_added": "Tastenkürzel hinzugefügt: {name}", "theme_group": "Theme Einstellungen", "general_group": "Allgemeine Einstellungen", "home_url_label": "Startseiten-URL:", "lang_group": "Spracheinstellungen", "lang_label": "Sprache auswählen:", "feat_group": "Datenschutz & Sicherheit", "pass_save_check": "Passwort-Manager aktivieren", "http_block_check": "Unsicheres HTTP blockieren", "cookies_check": "Cookies zulassen", "appearance_group": "Erscheinung", "font_size_label": "Grundschriftgröße (px):", "window_size_label": "Startfenstergröße (BxH):", "web_group": "Web-Funktionen", "js_check": "JavaScript aktivieren", "download_group": "Downloads", "download_path_label": "Download-Ordner:", "browse_button": "Durchsuchen", "tool_adblocker": "AdBlocker 🛡️", "tool_adblocker_desc": "Blockiert Werbung für schnelleres Browsing.", "tool_cookiecleaner": "Cookie Cleaner 🍪", "tool_cookiecleaner_desc": "Löscht Cookies automatisch beim Beenden.", "tool_trackerblocker": "Tracker Blocker 🕵️", "tool_trackerblocker_desc": "Blockiert Online-Tracking für mehr Privatsphäre.",},
    "es": {"title": "Navegador Lindo V10.8 :3", "file": "Archivo", "view": "Ver", "tools": "Herramientas", "bookmarks_menu": "Marcadores", "exit": "Salir", "back": f"{ICONS['back']} Atrás", "forward": f"{ICONS['forward']} Adelante", "reload": f"{ICONS['reload']} Recargar", "home": f"{ICONS['home']} Inicio", "settings": "Configuración...", "help": "Ayuda", "shortcuts_menu": f"{ICONS['shortcut']} Atajos", "help_title": "Acerca de Navegador Lindo V10.8", "help_content": "Ayuda", "status_settings_saved": "Configuración guardada.", "status_bookmark_added": "Marcador añadido!", "status_theme_change": "Tema cambiado a: {theme} modo.", "status_lang_change": "Idioma cambiado a: {lang}.", "status_ready": "¡Listo! :3", "status_error": "¡Error de carga! 😱", "search_placeholder": "Buscar en Google...", "url_placeholder": "Ingrese la URL aquí (ej. example.com)", "theme": "Tema", "light_mode": "Modo Claro ☀️", "dark_mode": "Modo Oscuro 🌙", "add_bookmark": "Añadir Marcador", "toolhub": "ToolHub", "settings_title": "Configuración", "settings_back": "Volver a Navegar", "toolhub_title": "ToolHub", "toolhub_back": "Volver a Navegar", "save_button": "Guardar", "tool_enable": "Habilitar", "tool_disable": "Deshabilitar", "shortcut_name": "Nombre:", "shortcut_url": "URL:", "shortcut_key": "Atajo (ej. F2, Ctrl+1):", "add_shortcut_q": "Nuevo Atajo", "shortcut_added": "Atajo añadido: {name}", "theme_group": "Configuración de Tema", "general_group": "Configuración General", "home_url_label": "URL de la Página de Inicio:", "lang_group": "Configuración de Idioma", "lang_label": "Seleccionar Idioma:", "feat_group": "Privacidad y Seguridad", "pass_save_check": "Habilitar Gestor de Contraseñas", "http_block_check": "Bloquear HTTP Inseguro", "cookies_check": "Permitir Cookies", "appearance_group": "Apariencia", "font_size_label": "Tamaño de Fuente Base (px):", "window_size_label": "Tamaño Inicial de Ventana (AxA):", "web_group": "Características Web", "js_check": "Habilitar JavaScript", "download_group": "Descargas", "download_path_label": "Carpeta de Descarga:", "browse_button": "Explorar", "tool_adblocker": "AdBlocker 🛡️", "tool_adblocker_desc": "Bloquea anuncios para una navegación más rápida.", "tool_cookiecleaner": "Cookie Cleaner 🍪", "tool_cookiecleaner_desc": "Borra automáticamente las cookies al salir.", "tool_trackerblocker": "Tracker Blocker 🕵️", "tool_trackerblocker_desc": "Bloquea el seguimiento en línea para la privacidad.",},
    "fr": {"title": "Navigateur Mignon V10.8 :3", "file": "Fichier", "view": "Affichage", "tools": "Outils", "bookmarks_menu": "Marque-pages", "exit": "Quitter", "back": f"{ICONS['back']} Retour", "forward": f"{ICONS['forward']} Avancer", "reload": f"{ICONS['reload']} Recharger", "home": f"{ICONS['home']} Accueil", "settings": "Paramètres...", "help": "Aide", "shortcuts_menu": f"{ICONS['shortcut']} Raccourcis", "help_title": "À propos de Navigateur Mignon V10.8", "help_content": "Aide", "status_settings_saved": "Paramètres enregistrés.", "status_bookmark_added": "Marque-page ajouté !", "status_theme_change": "Thème changé: mode {theme}.", "status_lang_change": "Langue changée: {lang}.", "status_ready": "Prêt ! :3", "status_error": "Erreur de chargement ! 😱", "search_placeholder": "Rechercher sur Google...", "url_placeholder": "Entrez l'URL ici (ex. example.com)", "theme": "Thème", "light_mode": "Mode Clair ☀️", "dark_mode": "Mode Sombre 🌙", "add_bookmark": "Ajouter un Marque-page", "toolhub": "ToolHub", "settings_title": "Paramètres", "settings_back": "Retour à la Navigation", "toolhub_title": "ToolHub", "toolhub_back": "Retour à la Navigation", "save_button": "Enregistrer", "tool_enable": "Activer", "tool_disable": "Désactiver", "shortcut_name": "Nom:", "shortcut_url": "URL:", "shortcut_key": "Raccourci (ex. F2, Ctrl+1):", "add_shortcut_q": "Nouveau Raccourci", "shortcut_added": "Raccourci ajouté: {name}", "theme_group": "Paramètres de Thème", "general_group": "Paramètres Généraux", "home_url_label": "URL de la Page d'Accueil:", "lang_group": "Paramètres de Langue", "lang_label": "Sélectionner la Langue:", "feat_group": "Confidentialité et Sécurité", "pass_save_check": "Activer le Gestionnaire de Mots de Passe", "http_block_check": "Bloquer HTTP Non Sécurisé", "cookies_check": "Autoriser les Cookies", "appearance_group": "Apparence", "font_size_label": "Taille de Police de Base (px):", "window_size_label": "Taille de la Fenêtre de Démarrage (LxH):", "web_group": "Fonctionnalités Web", "js_check": "Activer JavaScript", "download_group": "Téléchargements", "download_path_label": "Dossier de Téléchargement:", "browse_button": "Parcourir", "tool_adblocker": "AdBlocker 🛡️", "tool_adblocker_desc": "Bloque les publicités pour une navigation plus rapide.", "tool_cookiecleaner": "Cookie Cleaner 🍪", "tool_cookiecleaner_desc": "Efface automatiquement les cookies à la sortie.", "tool_trackerblocker": "Tracker Blocker 🕵️", "tool_trackerblocker_desc": "Bloque le suivi en ligne pour la confidentialité.",},
    "it": {"title": "Browser Carino V10.8 :3", "file": "File", "view": "Visualizza", "tools": "Strumenti", "bookmarks_menu": "Segnalibri", "exit": "Esci", "back": f"{ICONS['back']} Indietro", "forward": f"{ICONS['forward']} Avanti", "reload": f"{ICONS['reload']} Ricarica", "home": f"{ICONS['home']} Home", "settings": "Impostazioni...", "help": "Aiuto", "shortcuts_menu": f"{ICONS['shortcut']} Scorciatoie", "help_title": "Informazioni su Browser Carino V10.8", "help_content": "Aiuto", "status_settings_saved": "Impostazioni salvate.", "status_bookmark_added": "Segnalibro aggiunto!", "status_theme_change": "Tema cambiato: modalità {theme}.", "status_lang_change": "Lingua cambiata: {lang}.", "status_ready": "Pronto! :3", "status_error": "Errore di caricamento! 😱", "search_placeholder": "Cerca su Google...", "url_placeholder": "Inserisci l'URL qui (es. example.com)", "theme": "Tema", "light_mode": "Modalità Chiara ☀️", "dark_mode": "Modalità Scura 🌙", "add_bookmark": "Aggiungi Segnalibro", "toolhub": "ToolHub", "settings_title": "Impostazioni", "settings_back": "Torna alla Navigazione", "toolhub_title": "ToolHub", "toolhub_back": "Torna alla Navigazione", "save_button": "Salva", "tool_enable": "Abilita", "tool_disable": "Disabilita", "shortcut_name": "Nome:", "shortcut_url": "URL:", "shortcut_key": "Scorciatoia (es. F2, Ctrl+1):", "add_shortcut_q": "Nuova Scorciatoia", "shortcut_added": "Scorciatoia aggiunta: {name}", "theme_group": "Impostazioni Tema", "general_group": "Impostazioni Generali", "home_url_label": "URL della Home Page:", "lang_group": "Impostazioni Lingua", "lang_label": "Seleziona Lingua:", "feat_group": "Privacy e Sicurezza", "pass_save_check": "Abilita Gestore Password", "http_block_check": "Blocca HTTP Non Sicuro", "cookies_check": "Consenti Cookie", "appearance_group": "Aspetto", "font_size_label": "Dimensione Carattere Base (px):", "window_size_label": "Dimensione Finestra Iniziale (LxA):", "web_group": "Funzionalità Web", "js_check": "Abilita JavaScript", "download_group": "Download", "download_path_label": "Cartella Download:", "browse_button": "Sfoglia", "tool_adblocker": "AdBlocker 🛡️", "tool_adblocker_desc": "Blocca annunci per una navigazione più veloce.", "tool_cookiecleaner": "Cookie Cleaner 🍪", "tool_cookiecleaner_desc": "Cancella automaticamente i cookie all'uscita.", "tool_trackerblocker": "Tracker Blocker 🕵️", "tool_trackerblocker_desc": "Blocca il tracciamento online per la privacy.",},
    "pt": {"title": "Navegador Fofo V10.8 :3", "file": "Arquivo", "view": "Ver", "tools": "Ferramentas", "bookmarks_menu": "Favoritos", "exit": "Sair", "back": f"{ICONS['back']} Voltar", "forward": f"{ICONS['forward']} Avançar", "reload": f"{ICONS['reload']} Recarregar", "home": f"{ICONS['home']} Início", "settings": "Configurações...", "help": "Ajuda", "shortcuts_menu": f"{ICONS['shortcut']} Atalhos", "help_title": "Sobre o Navegador Fofo V10.8", "help_content": "Ajuda", "status_settings_saved": "Configurações salvas.", "status_bookmark_added": "Favorito adicionado!", "status_theme_change": "Tema alterado para: modo {theme}.", "status_lang_change": "Idioma alterado para: {lang}.", "status_ready": "Pronto! :3", "status_error": "Erro de carregamento! 😱", "search_placeholder": "Pesquisar no Google...", "url_placeholder": "Digite a URL aqui (ex. example.com)", "theme": "Tema", "light_mode": "Modo Claro ☀️", "dark_mode": "Modo Escuro 🌙", "add_bookmark": "Adicionar Favorito", "toolhub": "ToolHub", "settings_title": "Configurações", "settings_back": "Voltar à Navegação", "toolhub_title": "ToolHub", "toolhub_back": "Voltar à Navegação", "save_button": "Salvar", "tool_enable": "Ativar", "tool_disable": "Desativar", "shortcut_name": "Nome:", "shortcut_url": "URL:", "shortcut_key": "Atalho (ex. F2, Ctrl+1):", "add_shortcut_q": "Novo Atalho", "shortcut_added": "Atalho adicionado: {name}", "theme_group": "Configurações de Tema", "general_group": "Configurações Gerais", "home_url_label": "URL da Página Inicial:", "lang_group": "Configurações de Idioma", "lang_label": "Selecionar Idioma:", "feat_group": "Privacidade e Segurança", "pass_save_check": "Ativar Gerenciador de Senhas", "http_block_check": "Bloquear HTTP Inseguro", "cookies_check": "Permitir Cookies", "appearance_group": "Aparência", "font_size_label": "Tamanho da Fonte Base (px):", "window_size_label": "Tamanho Inicial da Janela (LxA):", "web_group": "Recursos Web", "js_check": "Ativar JavaScript", "download_group": "Downloads", "download_path_label": "Pasta de Download:", "browse_button": "Navegar", "tool_adblocker": "AdBlocker 🛡️", "tool_adblocker_desc": "Bloqueia anúncios para navegação mais rápida.", "tool_cookiecleaner": "Cookie Cleaner 🍪", "tool_cookiecleaner_desc": "Limpa automaticamente os cookies ao sair.", "tool_trackerblocker": "Tracker Blocker 🕵️", "tool_trackerblocker_desc": "Bloqueia rastreamento online para privacidade.",},
    "ru": {"title": "Милый Браузер V10.8 :3", "file": "Файл", "view": "Вид", "tools": "Инструменты", "bookmarks_menu": "Закладки", "exit": "Выход", "back": f"{ICONS['back']} Назад", "forward": f"{ICONS['forward']} Вперед", "reload": f"{ICONS['reload']} Обновить", "home": f"{ICONS['home']} Домой", "settings": "Настройки...", "help": "Помощь", "shortcuts_menu": f"{ICONS['shortcut']} Горячие клавиши", "help_title": "О Милом Браузере V10.8", "help_content": "Помощь", "status_settings_saved": "Настройки сохранены.", "status_bookmark_added": "Закладка добавлена!", "status_theme_change": "Тема изменена: режим {theme}.", "status_lang_change": "Язык изменен: {lang}.", "status_ready": "Готов! :3", "status_error": "Ошибка загрузки! 😱", "search_placeholder": "Искать в Google...", "url_placeholder": "Введите URL здесь (напр. example.com)", "theme": "Тема", "light_mode": "Светлый Режим ☀️", "dark_mode": "Темный Режим 🌙", "add_bookmark": "Добавить Закладку", "toolhub": "ToolHub", "settings_title": "Настройки", "settings_back": "Обратно к Просмотру", "toolhub_title": "ToolHub", "toolhub_back": "Обратно к Просмотру", "save_button": "Сохранить", "tool_enable": "Включить", "tool_disable": "Выключить", "shortcut_name": "Имя:", "shortcut_url": "URL:", "shortcut_key": "Горячая клавиша (напр. F2, Ctrl+1):", "add_shortcut_q": "Новая Горячая Клавиша", "shortcut_added": "Горячая клавиша добавлена: {name}", "theme_group": "Настройки Темы", "general_group": "Общие Настройки", "home_url_label": "URL Домашней Страницы:", "lang_group": "Настройки Языка", "lang_label": "Выбрать Язык:", "feat_group": "Конфиденциальность и Безопасность", "pass_save_check": "Включить Менеджер Паролей", "http_block_check": "Блокировать Небезопасный HTTP", "cookies_check": "Разрешить Cookie", "appearance_group": "Внешний Вид", "font_size_label": "Базовый Размер Шрифта (px):", "window_size_label": "Начальный Размер Окна (ШxВ):", "web_group": "Веб-Функции", "js_check": "Включить JavaScript", "download_group": "Загрузки", "download_path_label": "Папка для Загрузок:", "browse_button": "Обзор", "tool_adblocker": "AdBlocker 🛡️", "tool_adblocker_desc": "Блокирует рекламу для более быстрого просмотра.", "tool_cookiecleaner": "Cookie Cleaner 🍪", "tool_cookiecleaner_desc": "Автоматически очищает cookie при выходе.", "tool_trackerblocker": "Tracker Blocker 🕵️", "tool_trackerblocker_desc": "Блокирует онлайн-отслеживание для конфиденциальности.",},
    "zh": {"title": "可爱浏览器 V10.8 :3", "file": "文件", "view": "查看", "tools": "工具", "bookmarks_menu": "书签", "exit": "退出", "back": f"{ICONS['back']} 返回", "forward": f"{ICONS['forward']} 前进", "reload": f"{ICONS['reload']} 重新加载", "home": f"{ICONS['home']} 主页", "settings": "设置...", "help": "帮助", "shortcuts_menu": f"{ICONS['shortcut']} 快捷键", "help_title": "关于可爱浏览器 V10.8", "help_content": "帮助", "status_settings_saved": "设置已保存。", "status_bookmark_added": "书签已添加！", "status_theme_change": "主题已切换到: {theme} 模式。", "status_lang_change": "语言已切换到: {lang}。", "status_ready": "准备就绪! :3", "status_error": "加载错误! 😱", "search_placeholder": "在 Google 搜索...", "url_placeholder": "在此输入网址 (例如 example.com)", "theme": "主题", "light_mode": "浅色模式 ☀️", "dark_mode": "深色模式 🌙", "add_bookmark": "添加书签", "toolhub": "工具中心", "settings_title": "设置", "settings_back": "返回浏览", "toolhub_title": "工具中心", "toolhub_back": "返回浏览", "save_button": "保存", "tool_enable": "启用", "tool_disable": "禁用", "shortcut_name": "名称:", "shortcut_url": "网址:", "shortcut_key": "快捷键 (例如 F2, Ctrl+1):", "add_shortcut_q": "新快捷键", "shortcut_added": "快捷键已添加: {name}", "theme_group": "主题设置", "general_group": "一般设置", "home_url_label": "主页网址:", "lang_group": "语言设置", "lang_label": "选择语言:", "feat_group": "隐私和安全", "pass_save_check": "启用密码管理器", "http_block_check": "阻止不安全的 HTTP", "cookies_check": "允许 Cookie", "appearance_group": "外观", "font_size_label": "基础字体大小 (px):", "window_size_label": "初始窗口大小 (宽x高):", "web_group": "Web 功能", "js_check": "启用 JavaScript", "download_group": "下载", "download_path_label": "下载文件夹:", "browse_button": "浏览", "tool_adblocker": "广告拦截器 🛡️", "tool_adblocker_desc": "拦截广告以加快浏览速度。", "tool_cookiecleaner": "Cookie 清理器 🍪", "tool_cookiecleaner_desc": "退出时自动清除 Cookie。", "tool_trackerblocker": "跟踪器拦截器 🕵️", "tool_trackerblocker_desc": "阻止在线跟踪以保护隐私。",},
    "ja": {"title": "かわいいブラウザ V10.8 :3", "file": "ファイル", "view": "表示", "tools": "ツール", "bookmarks_menu": "ブックマーク", "exit": "終了", "back": f"{ICONS['back']} 戻る", "forward": f"{ICONS['forward']} 進む", "reload": f"{ICONS['reload']} 再読み込み", "home": f"{ICONS['home']} ホーム", "settings": "設定...", "help": "ヘルプ", "shortcuts_menu": f"{ICONS['shortcut']} ショートカット", "help_title": "かわいいブラウザ V10.8について", "help_content": "ヘルプ", "status_settings_saved": "設定を保存しました。", "status_bookmark_added": "ブックマークを追加しました！", "status_theme_change": "テーマを {theme} モードに切り替えました。", "status_lang_change": "言語を {lang} に切り替えました。", "status_ready": "準備完了! :3", "status_error": "読み込みエラー! 😱", "search_placeholder": "Google で検索...", "url_placeholder": "ここに URL を入力してください (例 example.com)", "theme": "テーマ", "light_mode": "ライトモード ☀️", "dark_mode": "ダークモード 🌙", "add_bookmark": "ブックマークを追加", "toolhub": "ツールハブ", "settings_title": "設定", "settings_back": "ブラウジングに戻る", "toolhub_title": "ツールハブ", "toolhub_back": "ブラウジングに戻る", "save_button": "保存", "tool_enable": "有効にする", "tool_disable": "無効にする", "shortcut_name": "名前:", "shortcut_url": "URL:", "shortcut_key": "ショートカット (例 F2, Ctrl+1):", "add_shortcut_q": "新しいショートカット", "shortcut_added": "ショートカットを追加しました: {name}", "theme_group": "テーマ設定", "general_group": "一般設定", "home_url_label": "ホームページの URL:", "lang_group": "言語設定", "lang_label": "言語を選択:", "feat_group": "プライバシーとセキュリティ", "pass_save_check": "パスワードマネージャーを有効にする", "http_block_check": "安全でない HTTP をブロック", "cookies_check": "Cookie を許可", "appearance_group": "外観", "font_size_label": "ベースフォントサイズ (px):", "window_size_label": "起動時のウィンドウサイズ (幅x高):", "web_group": "Web 機能", "js_check": "JavaScript を有効にする", "download_group": "ダウンロード", "download_path_label": "ダウンロードフォルダ:", "browse_button": "参照", "tool_adblocker": "広告ブロッカー 🛡️", "tool_adblocker_desc": "広告をブロックしてブラウジングを高速化します。", "tool_cookiecleaner": "Cookie クリーナー 🍪", "tool_cookiecleaner_desc": "終了時に Cookie を自動的にクリアします。", "tool_trackerblocker": "トラッカーブロッカー 🕵️", "tool_trackerblocker_desc": "プライバシーのためにオンライン追跡をブロックします。",},
    "ko": {"title": "귀여운 브라우저 V10.8 :3", "file": "파일", "view": "보기", "tools": "도구", "bookmarks_menu": "즐겨찾기", "exit": "종료", "back": f"{ICONS['back']} 뒤로", "forward": f"{ICONS['forward']} 앞으로", "reload": f"{ICONS['reload']} 새로고침", "home": f"{ICONS['home']} 홈", "settings": "설정...", "help": "도움말", "shortcuts_menu": f"{ICONS['shortcut']} 단축키", "help_title": "귀여운 브라우저 V10.8 정보", "help_content": "도움말", "status_settings_saved": "설정이 저장되었습니다.", "status_bookmark_added": "즐겨찾기가 추가되었습니다!", "status_theme_change": "테마 전환: {theme} 모드.", "status_lang_change": "언어 전환: {lang}.", "status_ready": "준비 완료! :3", "status_error": "로딩 오류! 😱", "search_placeholder": "Google 검색...", "url_placeholder": "여기에 URL 입력 (예: example.com)", "theme": "테마", "light_mode": "밝은 모드 ☀️", "dark_mode": "어두운 모드 🌙", "add_bookmark": "즐겨찾기 추가", "toolhub": "도구 허브", "settings_title": "설정", "settings_back": "브라우징으로 돌아가기", "toolhub_title": "도구 허브", "toolhub_back": "브라우징으로 돌아가기", "save_button": "저장", "tool_enable": "활성화", "tool_disable": "비활성화", "shortcut_name": "이름:", "shortcut_url": "URL:", "shortcut_key": "단축키 (예: F2, Ctrl+1):", "add_shortcut_q": "새 단축키", "shortcut_added": "단축키가 추가되었습니다: {name}", "theme_group": "테마 설정", "general_group": "일반 설정", "home_url_label": "홈페이지 URL:", "lang_group": "언어 설정", "lang_label": "언어 선택:", "feat_group": "개인 정보 및 보안", "pass_save_check": "암호 관리자 활성화", "http_block_check": "안전하지 않은 HTTP 차단", "cookies_check": "쿠키 허용", "appearance_group": "외관", "font_size_label": "기본 글꼴 크기 (px):", "window_size_label": "초기 창 크기 (너비x높이):", "web_group": "웹 기능", "js_check": "JavaScript 활성화", "download_group": "다운로드", "download_path_label": "다운로드 폴더:", "browse_button": "찾아보기", "tool_adblocker": "광고 차단기 🛡️", "tool_adblocker_desc": "더 빠른 브라우징을 위해 광고를 차단합니다.", "tool_cookiecleaner": "쿠키 클리너 🍪", "tool_cookiecleaner_desc": "종료 시 쿠키를 자동으로 삭제합니다.", "tool_trackerblocker": "추적 차단기 🕵️", "tool_trackerblocker_desc": "개인 정보 보호를 위해 온라인 추적을 차단합니다.",},
    "ar": {"title": "متصفح لطيف V10.8 :3", "file": "ملف", "view": "عرض", "tools": "أدوات", "bookmarks_menu": "الإشارات المرجعية", "exit": "خروج", "back": f"{ICONS['back']} رجوع", "forward": f"{ICONS['forward']} تقدم", "reload": f"{ICONS['reload']} تحديث", "home": f"{ICONS['home']} الصفحة الرئيسية", "settings": "الإعدادات...", "help": "مساعدة", "shortcuts_menu": f"{ICONS['shortcut']} الاختصارات", "help_title": "حول متصفح لطيف V10.8", "help_content": "مساعدة", "status_settings_saved": "تم حفظ الإعدادات.", "status_bookmark_added": "تمت إضافة الإشارة المرجعية!", "status_theme_change": "تم تبديل السمة: وضع {theme}.", "status_lang_change": "تم تبديل اللغة: {lang}.", "status_ready": "جاهز! :3", "status_error": "خطأ في التحميل! 😱", "search_placeholder": "البحث في جوجل...", "url_placeholder": "أدخل الرابط هنا (مثال example.com)", "theme": "السمة", "light_mode": "الوضع الفاتح ☀️", "dark_mode": "الوضع الداكن 🌙", "add_bookmark": "إضافة إشارة مرجعية", "toolhub": "مركز الأدوات", "settings_title": "الإعدادات", "settings_back": "العودة إلى التصفح", "toolhub_title": "مركز الأدوات", "toolhub_back": "العودة إلى التصفح", "save_button": "حفظ", "tool_enable": "تمكين", "tool_disable": "تعطيل", "shortcut_name": "الاسم:", "shortcut_url": "الرابط:", "shortcut_key": "الاختصار (مثال F2, Ctrl+1):", "add_shortcut_q": "اختصار جديد", "shortcut_added": "تمت إضافة الاختصار: {name}", "theme_group": "إعدادات السمة", "general_group": "إعدادات عامة", "home_url_label": "رابط الصفحة الرئيسية:", "lang_group": "إعدادات اللغة", "lang_label": "اختر اللغة:", "feat_group": "الخصوصية والأمان", "pass_save_check": "تمكين مدير كلمات المرور", "http_block_check": "حظر HTTP غير الآمن", "cookies_check": "السماح بملفات تعريف الارتباط", "appearance_group": "المظهر", "font_size_label": "حجم الخط الأساسي (بكسل):", "window_size_label": "حجم النافذة الأولي (عرضxارتفاع):", "web_group": "ميزات الويب", "js_check": "تمكين JavaScript", "download_group": "التنزيلات", "download_path_label": "مسار التنزيل:", "browse_button": "تصفح", "tool_adblocker": "حظر الإعلانات 🛡️", "tool_adblocker_desc": "يحظر الإعلانات لتصفح أسرع.", "tool_cookiecleaner": "منظف ملفات تعريف الارتباط 🍪", "tool_cookiecleaner_desc": "يمسح ملفات تعريف الارتباط تلقائيًا عند الخروج.", "tool_trackerblocker": "حظر التتبع 🕵️", "tool_trackerblocker_desc": "يحظر التتبع عبر الإنترنت من أجل الخصوصية.",},
}

# --- Súgó Ablak Osztály (ÚJ) ---
class HelpDialog(QDialog):
    def __init__(self, parent_browser):
        super().__init__(parent_browser)
        self.browser = parent_browser
        self.setWindowTitle(self.browser.tr("help_title"))
        self.setFixedWidth(500)
        self.setFixedHeight(500)
        self.setObjectName("HelpDialog")
        
        layout = QVBoxLayout(self)
        
        self.text_area = QTextEdit()
        self.text_area.setReadOnly(True)
        # Súgó tartalom beállítása az aktuális nyelven
        self.text_area.setMarkdown(self.browser.tr("help_content")) 
        self.text_area.setObjectName("HelpTextArea")
        
        layout.addWidget(self.text_area)
        
        close_button = QPushButton("OK")
        close_button.clicked.connect(self.accept)
        layout.addWidget(close_button)

        self.apply_theme()
    
    def apply_theme(self):
        """A súgó ablak stílusának beállítása a fő ablak témája alapján."""
        
        theme_name = self.browser.settings['theme']
        
        if theme_name == "dark":
            BG_COLOR = "#2C3E50"      
            TEXT_COLOR = "#F4F6F7"    
            ACCENT_COLOR = "#3498DB"
        else:
            BG_COLOR = "#F9F9F9"      
            TEXT_COLOR = "#000000"    
            ACCENT_COLOR = "#FF7043"

        self.setStyleSheet(f"""
            QDialog#HelpDialog {{ background-color: {BG_COLOR}; }}
            QTextEdit#HelpTextArea {{ 
                background-color: {BG_COLOR}; 
                color: {TEXT_COLOR};
                border: 1px solid {ACCENT_COLOR};
                font-family: '{BASE_FONT}', '{BASE_FONT_FALLBACK}', sans-serif;
            }}
            QPushButton {{
                background-color: {ACCENT_COLOR};
                color: white;
                border-radius: 5px;
                padding: 5px 15px;
            }}
        """)

# --- AnimatedButton osztály (Változatlan) ---
class AnimatedButton(QPushButton):
    
    def __init__(self, text, parent=None, base_width=200):
        super().__init__(text, parent)
        self.setMouseTracking(True)
        self.setObjectName("AnimatedButton")
        self.base_width = base_width
        self.setFixedWidth(base_width)
        self.setMinimumHeight(40) 

        self.anim = QPropertyAnimation(self, b"minimumWidth")
        self.anim.setDuration(150)
        self.anim.setEasingCurve(QEasingCurve.Type.InOutQuad)

    def enterEvent(self, event):
        self.anim.stop()
        self.anim.setStartValue(self.width())
        self.anim.setEndValue(self.base_width + 15)
        self.anim.start()
        super().enterEvent(event)

    def leaveEvent(self, event):
        self.anim.stop()
        self.anim.setStartValue(self.width())
        self.anim.setEndValue(self.base_width)
        self.anim.start()
        super().leaveEvent(event)

# --- ToolHubPage (Változatlan Logika) ---
class ToolHubPage(QWidget):
    
    def __init__(self, parent_browser):
        super().__init__()
        self.browser = parent_browser
        self.setObjectName("ToolHubPage")
        self.setup_ui()
        self.update_texts()
        
    def setup_ui(self):
        main_layout = QVBoxLayout(self)
        main_layout.setContentsMargins(50, 20, 50, 20)
        
        self.title = QLabel()
        self.title.setFont(QFont(BASE_FONT, 28)) 
        self.title.setObjectName("ToolHubTitle")
        main_layout.addWidget(self.title)
        main_layout.addSpacing(20)

        scroll_area = QScrollArea()
        scroll_area.setWidgetResizable(True)
        scroll_area.setObjectName("ToolHubScrollArea") 
        tools_content = QWidget()
        tools_content.setObjectName("ToolHubContent") 
        tools_layout = QVBoxLayout(tools_content)
        
        self.tools = [
            ("adblocker_enabled", "tool_adblocker_desc"),
            ("cookiecleaner_enabled", "tool_cookiecleaner_desc"),
            ("trackerblocker_enabled", "tool_trackerblocker_desc"),
        ]

        self.tool_widgets = {}

        for setting_key, desc_key in self.tools:
            tool_box = self.create_tool_box(setting_key, desc_key)
            tools_layout.addWidget(tool_box)
        
        tools_layout.addStretch(1)
        scroll_area.setWidget(tools_content)
        main_layout.addWidget(scroll_area)
        
        self.back_button = AnimatedButton("", base_width=300) 
        self.back_button.setObjectName("BackButton")
        self.back_button.clicked.connect(self.browser.show_browser_view)
        main_layout.addWidget(self.back_button, alignment=Qt.AlignmentFlag.AlignHCenter)

    def create_tool_box(self, setting_key, desc_key):
        group = QGroupBox()
        group.setObjectName("ToolBox")
        
        h_layout = QHBoxLayout(group)
        
        v_layout = QVBoxLayout()
        title_label = QLabel()
        title_label.setObjectName("ToolTitle")
        desc_label = QLabel()
        desc_label.setWordWrap(True)
        v_layout.addWidget(title_label)
        v_layout.addWidget(desc_label)
        v_layout.addStretch(1)

        self.tool_widgets[setting_key] = {
            'group': group,
            'title': title_label,
            'desc': desc_label,
            'button': QPushButton(),
        }
        
        button = self.tool_widgets[setting_key]['button']
        button.setCheckable(True)
        button.setChecked(self.browser.settings.get(setting_key, False))
        button.clicked.connect(lambda checked: self.toggle_tool(setting_key, checked))
        button.setFixedWidth(120)
        button.setObjectName("ToolToggleButton")

        h_layout.addLayout(v_layout)
        h_layout.addWidget(button, alignment=Qt.AlignmentFlag.AlignRight)
        
        return group
        
    def toggle_tool(self, setting_key, checked):
        self.browser.settings[setting_key] = checked
        self.browser.save_settings()
        self.update_tool_button(setting_key)
        
        # Dinamikus üzenet az aktuális nyelven
        tool_name = self.browser.tr(setting_key.replace('_enabled', '_tool')) if setting_key.endswith('_enabled') else setting_key
        status_msg = f"{tool_name} {'enabled' if checked else 'disabled'}." 
        if self.browser.settings['language'] == 'hu':
            status_msg = f"Eszköz '{tool_name}' {'engedélyezve' if checked else 'tiltva'}."
            
        self.browser.status_bar.showMessage(status_msg, 3000)

    def update_tool_button(self, setting_key):
        T = self.browser.tr
        button = self.tool_widgets[setting_key]['button']
        is_enabled = self.browser.settings.get(setting_key, False)
        
        button_text = T("tool_disable") if is_enabled else T("tool_enable")
        button.setText(button_text)
            
    def update_texts(self):
        T = self.browser.tr
        self.title.setText(T("toolhub_title"))
        self.back_button.setText(T("toolhub_back"))
        
        tool_titles = {
            "adblocker_enabled": T("tool_adblocker"),
            "cookiecleaner_enabled": T("tool_cookiecleaner"),
            "trackerblocker_enabled": T("tool_trackerblocker"),
        }

        for setting_key, desc_key in self.tools:
            widgets = self.tool_widgets[setting_key]
            widgets['title'].setText(tool_titles[setting_key])
            widgets['desc'].setText(T(desc_key))
            self.update_tool_button(setting_key)

# --- SettingsPage (Kiterjesztve Custom Shortcuts-al) ---
class SettingsPage(QWidget):
    
    def __init__(self, parent_browser):
        super().__init__()
        self.browser = parent_browser
        self.lang_map = {
            "English (en)": "en", "Magyar (hu)": "hu", "Deutsch (de)": "de", 
            "Español (es)": "es", "Français (fr)": "fr", "Italiano (it)": "it",
            "Português (pt)": "pt", "Русский (ru)": "ru", "中文 (zh)": "zh", 
            "日本語 (ja)": "ja", "한국어 (ko)": "ko", "العربية (ar)": "ar"
        }
        self.setObjectName("SettingsPage")
        self.setup_ui()
        self.update_texts() 
        self.load_shortcuts_list() # ÚJ: Parancsikonok betöltése
        
        # 1. Beállítás: Rádiógomb
        if self.browser.settings['theme'] == 'dark':
             self.dark_radio.setChecked(True)
        else:
             self.light_radio.setChecked(True)
             
        # 2. Nyelv ComboBox beállítása
        current_lang = self.browser.settings['language']
        # Fordított térkép a nyelvkódhoz tartozó szöveg megtalálásához
        lang_text = next(key for key, value in self.lang_map.items() if value == current_lang)
        index = self.lang_combo.findText(lang_text)
        if index != -1:
             self.lang_combo.setCurrentIndex(index)
        
        # 3. Összekapcsolás
        self.lang_combo.currentIndexChanged.connect(self.change_language)
        self.light_radio.toggled.connect(lambda checked: self.browser.set_theme("light") if checked else None)
        self.dark_radio.toggled.connect(lambda checked: self.browser.set_theme("dark") if checked else None)

    def setup_ui(self):
        main_layout = QVBoxLayout(self)
        main_layout.setContentsMargins(50, 20, 50, 20)
        
        self.title = QLabel()
        self.title.setFont(QFont(BASE_FONT, 28)) 
        self.title.setObjectName("SettingsTitle")
        main_layout.addWidget(self.title)
        main_layout.addSpacing(20)
        
        scroll_area = QScrollArea()
        scroll_area.setWidgetResizable(True)
        scroll_area.setObjectName("SettingsScrollArea") 
        
        settings_content = QWidget()
        settings_content.setObjectName("SettingsContent") 
        settings_layout = QVBoxLayout(settings_content)

        # 1. Téma Beállítások (Változatlan)
        self.theme_group = QGroupBox()
        theme_layout = QVBoxLayout(self.theme_group)
        self.light_radio = QRadioButton()
        self.dark_radio = QRadioButton()
        theme_layout.addWidget(self.light_radio)
        theme_layout.addWidget(self.dark_radio)
        settings_layout.addWidget(self.theme_group)
        
        # 2. Nyelv Beállítások (Változatlan elrendezés, bővített lang_map)
        self.lang_group = QGroupBox()
        lang_layout = QHBoxLayout(self.lang_group)
        self.lang_label = QLabel()
        self.lang_combo = QComboBox()
        self.lang_combo.addItems(self.lang_map.keys())
        lang_layout.addWidget(self.lang_label)
        lang_layout.addWidget(self.lang_combo)
        settings_layout.addWidget(self.lang_group)

        # 3. Általános Beállítások (Változatlan)
        self.home_group = QGroupBox()
        home_layout = QHBoxLayout(self.home_group)
        self.home_url_label = QLabel()
        self.home_url_input = QLineEdit(self.browser.settings['home_url'])
        home_layout.addWidget(self.home_url_label)
        home_layout.addWidget(self.home_url_input)
        settings_layout.addWidget(self.home_group)

        # 4. Parancsikonok (ÚJ Rész)
        self.shortcut_group = QGroupBox()
        self.shortcut_group.setTitle(self.browser.tr("shortcuts_menu"))
        shortcut_layout = QVBoxLayout(self.shortcut_group)
        
        self.shortcut_list = QListWidget()
        self.shortcut_list.setFixedHeight(150)
        shortcut_layout.addWidget(self.shortcut_list)

        shortcut_buttons_layout = QHBoxLayout()
        self.add_shortcut_button = QPushButton("ADD") # Text will be updated in update_texts
        self.add_shortcut_button.clicked.connect(self.add_new_shortcut)
        
        self.remove_shortcut_button = QPushButton("REMOVE") # Text will be updated in update_texts
        self.remove_shortcut_button.clicked.connect(self.remove_selected_shortcut)
        
        shortcut_buttons_layout.addWidget(self.add_shortcut_button)
        shortcut_buttons_layout.addWidget(self.remove_shortcut_button)
        shortcut_layout.addLayout(shortcut_buttons_layout)
        settings_layout.addWidget(self.shortcut_group)

        # 5. Megjelenés (Változatlan)
        self.appearance_group = QGroupBox()
        appearance_layout = QVBoxLayout(self.appearance_group)
        font_layout = QHBoxLayout()
        self.font_size_label = QLabel()
        self.font_size_slider = QSlider(Qt.Orientation.Horizontal)
        self.font_size_slider.setRange(8, 16)
        self.font_size_slider.setTickInterval(1)
        self.font_size_slider.setValue(self.browser.settings['font_size'])
        self.font_size_slider.valueChanged.connect(self.update_font_size_preview)
        self.font_size_preview = QLabel(str(self.browser.settings['font_size']))
        font_layout.addWidget(self.font_size_label)
        font_layout.addWidget(self.font_size_slider)
        font_layout.addWidget(self.font_size_preview)
        appearance_layout.addLayout(font_layout)
        window_size_layout = QHBoxLayout()
        self.window_size_label = QLabel()
        self.window_width_input = QLineEdit(str(self.browser.settings['window_width']))
        self.window_height_input = QLineEdit(str(self.browser.settings['window_height']))
        self.window_width_input.setFixedWidth(60)
        self.window_height_input.setFixedWidth(60)
        window_size_layout.addWidget(self.window_size_label)
        window_size_layout.addWidget(QLabel("Sz:"))
        window_size_layout.addWidget(self.window_width_input)
        window_size_layout.addWidget(QLabel("M:"))
        window_size_layout.addWidget(self.window_height_input)
        window_size_layout.addStretch(1)
        appearance_layout.addLayout(window_size_layout)
        settings_layout.addWidget(self.appearance_group)

        # 6. Adatvédelem és Biztonság (Változatlan)
        self.feat_group = QGroupBox()
        feat_layout = QVBoxLayout(self.feat_group)
        self.pass_save_check = QCheckBox()
        self.pass_save_check.setChecked(self.browser.settings['password_save_enabled'])
        feat_layout.addWidget(self.pass_save_check)
        self.http_block_check = QCheckBox()
        self.http_block_check.setChecked(self.browser.settings['block_http'])
        feat_layout.addWidget(self.http_block_check)
        self.cookies_check = QCheckBox()
        self.cookies_check.setChecked(self.browser.settings['allow_cookies'])
        feat_layout.addWidget(self.cookies_check)
        settings_layout.addWidget(self.feat_group)

        # 7. Webes Funkciók (Változatlan)
        self.web_group = QGroupBox()
        web_layout = QVBoxLayout(self.web_group)
        self.js_check = QCheckBox()
        self.js_check.setChecked(self.browser.settings['enable_js'])
        web_layout.addWidget(self.js_check)
        settings_layout.addWidget(self.web_group)

        # 8. Letöltések (Változatlan)
        self.download_group = QGroupBox()
        download_inner_layout = QHBoxLayout()
        self.download_path_label = QLabel()
        self.download_path_input = QLineEdit(self.browser.settings['download_path'])
        self.browse_button = QPushButton()
        self.browse_button.clicked.connect(self.select_download_folder)
        download_inner_layout.addWidget(self.download_path_input)
        download_inner_layout.addWidget(self.browse_button)
        self.download_group.setLayout(download_inner_layout)
        settings_layout.addWidget(self.download_group)
        
        # 9. Mentés és Vissza (Változatlan)
        self.save_button = AnimatedButton("", base_width=300) 
        self.save_button.clicked.connect(self.save_all_settings)
        settings_layout.addWidget(self.save_button, alignment=Qt.AlignmentFlag.AlignHCenter)
        
        settings_layout.addStretch(1)

        scroll_area.setWidget(settings_content)
        main_layout.addWidget(scroll_area)
        
        self.back_button = AnimatedButton("", base_width=300) 
        self.back_button.setObjectName("BackButton")
        self.back_button.clicked.connect(self.browser.show_browser_view)
        main_layout.addWidget(self.back_button, alignment=Qt.AlignmentFlag.AlignHCenter)

    def load_shortcuts_list(self):
        """Betölti a mentett parancsikonokat a ListWidget-be."""
        self.shortcut_list.clear()
        shortcuts = self.browser.load_shortcuts()
        for key, data in shortcuts.items():
            item_text = f"[{key}] - {data['name']} ({data['url']})"
            item = QListWidgetItem(item_text, self.shortcut_list)
            item.setData(Qt.ItemDataRole.UserRole, key) 

    def add_new_shortcut(self):
        """Hozzáad egy új parancsikont interaktív bevitellel."""
        T = self.browser.tr
        shortcuts = self.browser.load_shortcuts()
        
        # 1. Név
        name, ok = QInputDialog.getText(self, T("add_shortcut_q"), T("shortcut_name"))
        if not ok or not name: return

        # 2. URL
        url, ok = QInputDialog.getText(self, T("add_shortcut_q"), T("shortcut_url"))
        if not ok or not url: return

        # 3. Hotkey
        key_str, ok = QInputDialog.getText(self, T("add_shortcut_q"), T("shortcut_key"))
        if not ok or not key_str: return

        if key_str in shortcuts:
            QMessageBox.warning(self, "Warning", f"The hotkey '{key_str}' already exists.")
            return

        if not url.startswith(('http://', 'https://')):
            url = 'https://' + url

        shortcuts[key_str] = {'name': name, 'url': url}
        self.browser.save_shortcuts(shortcuts)
        self.load_shortcuts_list()
        self.browser.create_menu_bar() 
        self.browser.status_bar.showMessage(T("shortcut_added", name=name), 5000)

    def remove_selected_shortcut(self):
        """Eltávolítja a kiválasztott parancsikont."""
        selected_item = self.shortcut_list.currentItem()
        if not selected_item: return

        key_to_remove = selected_item.data(Qt.ItemDataRole.UserRole)
        shortcuts = self.browser.load_shortcuts()

        if key_to_remove in shortcuts:
            del shortcuts[key_to_remove]
            self.browser.save_shortcuts(shortcuts)
            self.load_shortcuts_list()
            self.browser.create_menu_bar()
            self.browser.status_bar.showMessage(f"Shortcut '{key_to_remove}' removed.", 5000)

    def select_download_folder(self):
        folder = QFileDialog.getExistingDirectory(self, self.browser.tr("download_path_label"), self.download_path_input.text())
        if folder:
            self.download_path_input.setText(folder)

    def update_font_size_preview(self, value):
        self.font_size_preview.setText(str(value))
        
    def change_language(self):
        selected_lang_key = self.lang_combo.currentText()
        new_lang = self.lang_map[selected_lang_key]
        self.browser.set_language(new_lang)

    def save_all_settings(self):
        try:
            self.browser.settings['window_width'] = int(self.window_width_input.text())
            self.browser.settings['window_height'] = int(self.window_height_input.text())
        except ValueError:
            self.browser.settings['window_width'] = 1400 
            self.browser.settings['window_height'] = 900 

        self.browser.settings['home_url'] = self.home_url_input.text()
        self.browser.settings['password_save_enabled'] = self.pass_save_check.isChecked()
        self.browser.settings['block_http'] = self.http_block_check.isChecked()
        self.browser.settings['allow_cookies'] = self.cookies_check.isChecked()
        self.browser.settings['font_size'] = self.font_size_slider.value()
        self.browser.settings['enable_js'] = self.js_check.isChecked()
        self.browser.settings['download_path'] = self.download_path_input.text()
        
        self.browser.configure_web_engine()
        self.browser.save_settings()
        self.browser.status_bar.showMessage(self.browser.tr("status_settings_saved"), 5000)

    def update_texts(self):
        T = self.browser.tr
        self.title.setText(T("settings_title"))
        
        self.theme_group.setTitle(T("theme_group"))
        self.light_radio.setText(T("light_mode"))
        self.dark_radio.setText(T("dark_mode"))
        
        self.home_group.setTitle(T("general_group"))
        self.home_url_label.setText(T("home_url_label"))
        
        self.save_button.setText(T("save_button"))
        self.back_button.setText(T("settings_back"))
        
        self.lang_group.setTitle(T("lang_group"))
        self.lang_label.setText(T("lang_label"))
        
        self.feat_group.setTitle(T("feat_group"))
        self.pass_save_check.setText(T("pass_save_check"))
        self.http_block_check.setText(T("http_block_check"))
        self.cookies_check.setText(T("cookies_check"))
        
        self.appearance_group.setTitle(T("appearance_group"))
        self.font_size_label.setText(T("font_size_label"))
        self.window_size_label.setText(T("window_size_label"))
        
        self.web_group.setTitle(T("web_group"))
        self.js_check.setText(T("js_check"))
        
        self.download_group.setTitle(T("download_group"))
        self.download_path_label.setText(T("download_path_label"))
        self.browse_button.setText(T("browse_button"))

        self.shortcut_group.setTitle(T("shortcuts_menu"))
        self.add_shortcut_button.setText("⚡ " + T("add_shortcut_q")) 
        self.remove_shortcut_button.setText("🗑️ Remove Shortcut") # Kézzel írt szöveg, mivel nincs LOCALE kulcs

        # Nyelv ComboBox frissítése
        current_lang = self.browser.settings['language']
        lang_text = next((key for key, value in self.lang_map.items() if value == current_lang), "English (en)")
        index = self.lang_combo.findText(lang_text)
        if index != -1:
             self.lang_combo.setCurrentIndex(index)


# --- Fő Böngésző Osztály ---
class GuineaPigBrowser(QMainWindow):
    
    def __init__(self):
        super().__init__()
        
        self.load_settings()
        
        self.setGeometry(100, 100, self.settings['window_width'], self.settings['window_height'])
        self.setWindowTitle(self.tr("title"))
        
        qapp = QApplication.instance()
        qapp.setFont(QFont(BASE_FONT, 10))

        self.browser = QWebEngineView()
        self.browser.setUrl(QUrl(self.settings['home_url'])) 
        self.browser.page().profile().downloadRequested.connect(self.handle_download_request)
        
        self.browser_container = QWidget() 
        self.settings_container = SettingsPage(self) 
        self.toolhub_container = ToolHubPage(self)

        self.main_stack = QWidget()
        self.main_layout = QVBoxLayout(self.main_stack)
        self.main_layout.addWidget(self.browser_container)
        self.main_layout.addWidget(self.settings_container)
        self.main_layout.addWidget(self.toolhub_container) 
        self.main_layout.setContentsMargins(0, 0, 0, 0)
        self.setCentralWidget(self.main_stack)
        
        self.setup_browser_ui()
        self.create_menu_bar()
        
        self.apply_theme_and_locale()
        self.configure_web_engine()
        self.show_browser_view() 
        
        self.window_anim = QPropertyAnimation(self, b"windowOpacity")
        self.window_anim.setDuration(400)
        self.window_anim.setStartValue(0.0)
        self.window_anim.setEndValue(1.0)
        self.setWindowOpacity(0.0) 
        self.window_anim.start()

    def load_shortcuts(self):
        if os.path.exists(SHORTCUTS_FILE):
            try:
                with open(SHORTCUTS_FILE, 'r') as f:
                    return json.load(f)
            except (json.JSONDecodeError, FileNotFoundError):
                pass
        # Alapértelmezett parancsikonok
        return {
            "Ctrl+1": {"name": "YouTube", "url": "https://www.youtube.com"},
            "Ctrl+2": {"name": "Google", "url": "https://www.google.com"},
            "Ctrl+3": {"name": "GitHub", "url": "https://www.github.com"},
        }

    def save_shortcuts(self, shortcuts):
        with open(SHORTCUTS_FILE, 'w') as f:
            json.dump(shortcuts, f, indent=4)
            
    def handle_download_request(self, download):
        T = self.tr
        download.setPath(os.path.join(self.settings['download_path'], download.downloadFileName()))
        download.accept()
        # Nincs download_started LOCALE kulcs, de a T() nem okoz hibát (MISSING_download_started)
        self.status_bar.showMessage(f"Download started: {download.downloadFileName()}", 8000)

    def tr(self, key, **kwargs):
        lang = self.settings.get('language', 'en') # Alapértelmezett: angol
        text = LOCALE.get(lang, LOCALE['en']).get(key, f"MISSING_{key}")
        return text.format(**kwargs)

    def load_settings(self):
        default_settings = {
            'theme': 'light', 'language': 'en', # ALAPÉRTELMEZETT NYELV: ANGOL
            'home_url': "https://www.google.com/search?q=cute+guinea+pigs",
            'password_save_enabled': False, 'block_http': True, 'allow_cookies': True,
            'font_size': 10, 'enable_js': True,
            'window_width': 1400, 'window_height': 900,
            'download_path': QDir.homePath(),
            'adblocker_enabled': False,
            'cookiecleaner_enabled': False,
            'trackerblocker_enabled': False,
        }
        
        if os.path.exists(SETTINGS_FILE):
            try:
                with open(SETTINGS_FILE, 'r') as f:
                    loaded_settings = json.load(f)
                    self.settings = {**default_settings, **loaded_settings}
                return
            except json.JSONDecodeError:
                pass
                
        self.settings = default_settings
        self.save_settings()
        
    def save_settings(self):
        with open(SETTINGS_FILE, 'w') as f:
            json.dump(self.settings, f, indent=4)
            
    def load_bookmarks(self):
        if os.path.exists(BOOKMARKS_FILE):
            try:
                with open(BOOKMARKS_FILE, 'r') as f:
                    return json.load(f)
            except (json.JSONDecodeError, FileNotFoundError):
                pass
        return {}

    def save_bookmarks(self, bookmarks):
        with open(BOOKMARKS_FILE, 'w') as f:
            json.dump(bookmarks, f, indent=4)

    def add_current_bookmark(self):
        url = self.browser.url().toString()
        title = self.browser.page().title()
        
        bookmarks = self.load_bookmarks()
        bookmarks[title] = url
        self.save_bookmarks(bookmarks)
        self.status_bar.showMessage(self.tr("status_bookmark_added"), 3000)
        self.create_menu_bar() 
        
    def configure_web_engine(self):
        profile = self.browser.page().profile()

        self.browser.settings().setAttribute(self.browser.settings().WebAttribute.JavascriptEnabled, self.settings['enable_js'])
             
        policy = profile.PersistentCookiesPolicy.AllowPersistentCookies if self.settings['allow_cookies'] else profile.PersistentCookiesPolicy.NoPersistentCookies
        profile.setPersistentCookiesPolicy(policy)

        self.browser.settings().setFontSize(self.browser.settings().FontSize.DefaultFontSize, self.settings['font_size'])
        
        profile.setDownloadPath(self.settings['download_path'])
        
    def set_language(self, lang_code):
        self.settings['language'] = lang_code
        self.apply_theme_and_locale()
        self.save_settings()
        self.status_bar.showMessage(self.tr("status_lang_change", lang=lang_code.upper()), 3000)

    def set_theme(self, theme_name):
        self.settings['theme'] = theme_name
        self.apply_theme_and_locale()
        self.save_settings()
        self.status_bar.showMessage(self.tr("status_theme_change", theme=theme_name.capitalize()), 3000)
    
    def apply_theme_and_locale(self):
        self.setStyleSheet(self.get_main_style(self.settings['theme']))
        
        # Mivel a HelpDialog és a SettingsPage is QWidget, nekik is frissíteni kell a stílusukat és szövegüket.
        if hasattr(self, 'settings_container') and self.settings_container:
            self.settings_container.setStyleSheet(self.get_settings_page_style())
            self.settings_container.update_texts()
            
        if hasattr(self, 'toolhub_container') and self.toolhub_container:
            self.toolhub_container.setStyleSheet(self.get_toolhub_page_style())
            self.toolhub_container.update_texts()
            
        # Ha a HelpDialógus nyitva van, frissítjük a témáját
        for widget in QApplication.topLevelWidgets():
            if isinstance(widget, HelpDialog):
                widget.apply_theme()
        
        self.setWindowTitle(self.tr("title"))
        
        if hasattr(self, 'url_bar') and self.url_bar:
            self.url_bar.setPlaceholderText(self.tr("url_placeholder"))
            self.search_bar.setPlaceholderText(self.tr("search_placeholder"))
        
        self.create_menu_bar()
        
        # Navigációs gombok feliratainak frissítése
        if hasattr(self, 'navigation_bar') and self.navigation_bar:
            self.navigation_bar.actions()[0].setText(self.tr("back"))
            self.navigation_bar.actions()[1].setText(self.tr("forward"))
            self.navigation_bar.actions()[2].setText(self.tr("reload"))
            self.navigation_bar.actions()[3].setText(self.tr("home"))
        
    def create_menu_bar(self):
        if self.menuBar():
            self.menuBar().clear()
        
        menu_bar = self.menuBar()
        
        # --- Fájl menü ---
        file_menu = menu_bar.addMenu(self.tr("file"))
        action_exit = QAction(f"{ICONS['exit']} {self.tr('exit')}", self)
        action_exit.triggered.connect(self.close)
        action_exit.setShortcut(QKeySequence("Ctrl+Q")) 
        file_menu.addAction(action_exit)

        # --- Nézet menü ---
        view_menu = menu_bar.addMenu(self.tr("view"))
        theme_menu = view_menu.addMenu(self.tr("theme"))
        action_light = QAction(self.tr("light_mode"), self)
        action_light.triggered.connect(lambda: self.set_theme("light"))
        theme_menu.addAction(action_light)
        action_dark = QAction(self.tr("dark_mode"), self)
        action_dark.triggered.connect(lambda: self.set_theme("dark"))
        theme_menu.addAction(action_dark)
        
        # --- Könyvjelzők menü ---
        bookmark_menu = menu_bar.addMenu(self.tr("bookmarks_menu"))
        action_add = QAction(f"{ICONS['bookmark_add']} {self.tr('add_bookmark')}", self)
        action_add.triggered.connect(self.add_current_bookmark)
        action_add.setShortcut(QKeySequence("Ctrl+D")) 
        bookmark_menu.addAction(action_add)
        bookmark_menu.addSeparator()
        bookmarks = self.load_bookmarks()
        for title, url in bookmarks.items():
            action = QAction(f"📖 {title}", self)
            action.triggered.connect(lambda _, u=url: self.browser.setUrl(QUrl(u)))
            bookmark_menu.addAction(action)

        # --- Parancsikonok menü (ÚJ) ---
        shortcut_menu = menu_bar.addMenu(self.tr("shortcuts_menu"))
        shortcuts = self.load_shortcuts()
        if shortcuts:
            for key, data in shortcuts.items():
                action = QAction(f"[{key}] {data['name']}", self)
                action.setShortcut(QKeySequence(key))
                action.triggered.connect(lambda _, u=data['url']: self.browser.setUrl(QUrl(u)))
                shortcut_menu.addAction(action)
        else:
            shortcut_menu.addAction(QAction("No custom shortcuts set.", self))

        # --- Eszközök menü ---
        tools_menu = menu_bar.addMenu(self.tr("tools"))
        
        action_settings = QAction(f"{ICONS['settings']} {self.tr('settings')}", self)
        action_settings.triggered.connect(self.show_settings_view)
        action_settings.setShortcut(QKeySequence("Ctrl+Shift+S")) 
        tools_menu.addAction(action_settings)
        
        action_toolhub = QAction(f"{ICONS['toolhub']} {self.tr('toolhub')}", self)
        action_toolhub.triggered.connect(self.show_toolhub_view)
        tools_menu.addAction(action_toolhub)
        
        # --- Súgó menü (ÚJ) ---
        help_menu = menu_bar.addMenu(self.tr("help"))
        action_about = QAction(self.tr("help_title"), self)
        action_about.triggered.connect(self.show_help_dialog)
        help_menu.addAction(action_about)


    def show_browser_view(self):
        self.browser_container.show()
        self.settings_container.hide()
        self.toolhub_container.hide()

    def show_settings_view(self):
        self.settings_container.load_shortcuts_list() # Frissíti a listát megnyitáskor
        self.settings_container.show()
        self.browser_container.hide()
        self.toolhub_container.hide()
        self.settings_container.update_texts() 

    def show_toolhub_view(self):
        self.toolhub_container.show()
        self.browser_container.hide()
        self.settings_container.hide()
        self.toolhub_container.update_texts()
        
    def show_help_dialog(self):
        dialog = HelpDialog(self)
        dialog.exec()

    def setup_browser_ui(self):
        main_layout = QVBoxLayout(self.browser_container)
        main_layout.setContentsMargins(5, 5, 5, 5) 
        
        self.navigation_bar = QToolBar("Navigáció")
        self.navigation_bar.setIconSize(QSize(28, 28))
        self.navigation_bar.setMovable(False)
        main_layout.addWidget(self.navigation_bar)
        
        self.add_navigation_actions()
        
        self.search_bar = QLineEdit()
        self.search_bar.returnPressed.connect(self.search_on_google)
        self.navigation_bar.addWidget(self.search_bar)
        
        self.url_bar = QLineEdit()
        self.url_bar.returnPressed.connect(self.navigal_az_urlre) 
        main_layout.addWidget(self.url_bar)
        main_layout.addWidget(self.browser)
        
        self.status_bar = QStatusBar()
        self.setStatusBar(self.status_bar)
        
        self.progress_bar = QProgressBar()
        self.progress_bar.setRange(0, 100)
        self.progress_bar.setVisible(False)
        self.status_bar.addWidget(self.progress_bar)
        
        self.browser.urlChanged.connect(self.frissit_url_bar)
        self.browser.loadProgress.connect(self.frissit_betoltes_jelzo)
        self.browser.loadFinished.connect(self.handle_load_finished)
        self.browser.titleChanged.connect(self.update_title)
        self.frissit_url_bar(QUrl(self.settings['home_url']))

    def add_navigation_actions(self):
        
        # Vissza
        vissza_gomb = QAction(self.tr("back"), self)
        vissza_gomb.triggered.connect(self.browser.back)
        vissza_gomb.setShortcut(QKeySequence("Ctrl+Left")) 
        self.navigation_bar.addAction(vissza_gomb)
        
        # Előre
        elore_gomb = QAction(self.tr("forward"), self)
        elore_gomb.triggered.connect(self.browser.forward)
        elore_gomb.setShortcut(QKeySequence("Ctrl+Right"))
        self.navigation_bar.addAction(elore_gomb)
        
        # Frissítés
        frissit_gomb = QAction(self.tr("reload"), self)
        frissit_gomb.triggered.connect(self.browser.reload)
        frissit_gomb.setShortcut(QKeySequence("F5")) 
        self.navigation_bar.addAction(frissit_gomb)
        
        # Kezdőlap
        kezdolap_gomb = QAction(self.tr("home"), self)
        kezdolap_gomb.triggered.connect(lambda: self.browser.setUrl(QUrl(self.settings['home_url'])))
        kezdolap_gomb.setShortcut(QKeySequence("Ctrl+Home"))
        self.navigation_bar.addAction(kezdolap_gomb)
        
        self.navigation_bar.addSeparator()

    def navigal_az_urlre(self):
        url = self.url_bar.text().strip()
        if not url: return
        
        is_insecure = not url.startswith(('http://', 'https://')) or url.startswith('http://')
        
        if is_insecure and self.settings['block_http']:
            self.status_bar.showMessage("Settings block insecure HTTP/unknown protocol pages.", 5000)
            if not url.startswith('https://'):
                url = 'https://' + url
        elif not url.startswith(('http://', 'https://')):
            url = 'http://' + url 
            
        self.browser.setUrl(QUrl(url))
        
    def search_on_google(self):
        query = self.search_bar.text().strip()
        if not query: return
        search_url = f"https://www.google.com/search?q={query}"
        self.browser.setUrl(QUrl(search_url))

    def frissit_url_bar(self, q):
        self.url_bar.setText(q.toString())
        self.url_bar.setCursorPosition(0) 

    def update_title(self, title):
        self.setWindowTitle(f"🐹 {title} - {self.tr('title')}")

    def frissit_betoltes_jelzo(self, progress):
        self.progress_bar.setValue(progress)
        self.progress_bar.setVisible(progress < 100)

    def handle_load_finished(self, ok):
        self.progress_bar.setVisible(False)
        if not ok:
            self.status_bar.showMessage(self.tr("status_error"))
        else:
            self.status_bar.showMessage(self.tr("status_ready"))
            self.sync_google_theme() 

    def sync_google_theme(self):
        current_url = self.browser.url().toString()
        if "google.com" in current_url:
            
            theme = self.settings['theme']
            
            if theme == 'dark':
                js_script = """
                (function() {
                    if (document.documentElement) {
                        document.documentElement.setAttribute('data-color-theme', 'dark');
                    }
                    if (document.body) {
                        document.body.style.backgroundColor = '#202124';
                        document.body.style.color = '#e8eaed';
                    }
                    var style = document.createElement('style');
                    style.innerHTML = 'body, #main, .srp, #cnt { background-color: #202124 !important; } ' +
                                      'a:not(.ab_button) { color: #8ab4f8 !important; } ' +
                                      'div, span, p, h1, h2, h3, h4, h5, h6, input { color: #e8eaed !important; } ' +
                                      '#searchform, #hplogo, .RNNXgb, .tF2Cxc { filter: invert(100%) hue-rotate(180deg) !important; }' +
                                      'img:not(#hplogo), .search-results { filter: brightness(0.8) contrast(1.2) !important; }';
                    style.setAttribute('data-dark-mode-fix', 'true');
                    document.head.appendChild(style);
                })();
                """
            else: # light
                js_script = """
                (function() {
                    if (document.documentElement) {
                        document.documentElement.removeAttribute('data-color-theme');
                    }
                    var dark_style = document.querySelector('style[data-dark-mode-fix]');
                    if (dark_style) dark_style.remove();
                })();
                """
            
            if self.settings['enable_js']:
                 self.browser.page().runJavaScript(js_script)

    # --- Stílus Metódusok (Változatlan) ---

    def get_main_style(self, theme_name):
        FONT_FAMILY = f"'{BASE_FONT}', '{BASE_FONT_FALLBACK}', sans-serif;"
        
        if theme_name == "dark":
            BG_COLOR = "#2C3E50"      
            PRIMARY_COLOR = "#34495E"
            ACCENT_COLOR = "#3498DB"  
            TEXT_COLOR = "#F4F6F7"    
            BORDER_COLOR = "#5D6D7E"
            BUTTON_COLOR = "#3498DB"
            MENU_TEXT_COLOR = "#F4F6F7"
            COMBO_TEXT_COLOR = "#F4F6F7" 
            COMBO_BG_COLOR = "#34495E"
            LINE_EDIT_BG = "#FFFFFF" 
            LINE_EDIT_TEXT = "#000000" 
        else: 
            BG_COLOR = "#F9F9F9"      
            PRIMARY_COLOR = "#FFECB3" 
            ACCENT_COLOR = "#FF7043"  
            TEXT_COLOR = "#000000"    
            BORDER_COLOR = "#D32F2F"  
            BUTTON_COLOR = "#FFC0CB"  
            MENU_TEXT_COLOR = "#000000" 
            COMBO_TEXT_COLOR = "#000000"
            COMBO_BG_COLOR = "#FFFFFF"
            LINE_EDIT_BG = "#FFFFFF"
            LINE_EDIT_TEXT = "#000000"
        
        return f"""
            QMainWindow {{ background-color: {BG_COLOR}; }}
            QWidget {{ color: {TEXT_COLOR}; font-family: {FONT_FAMILY}; }}
            
            QMenuBar, QMenu {{ 
                background-color: {PRIMARY_COLOR}; 
                color: {MENU_TEXT_COLOR}; 
                border: 1px solid {BORDER_COLOR}; 
            }}
            QMenuBar::item, QMenu::item {{
                 color: {MENU_TEXT_COLOR}; 
            }}
            QMenuBar::item:selected, QMenu::item:selected {{ 
                background-color: {ACCENT_COLOR}; 
                color: #FFFFFF; 
            }}
            
            QToolBar {{ background-color: {PRIMARY_COLOR}; border: none; padding: 5px; }}
            
            QToolButton {{
                background-color: transparent;
                border: none;
                padding: 8px;
                color: {MENU_TEXT_COLOR};
                font-weight: bold;
            }}
            QToolButton:hover {{
                background-color: rgba({QColor(ACCENT_COLOR).red()}, {QColor(ACCENT_COLOR).green()}, {QColor(ACCENT_COLOR).blue()}, 150);
                border-radius: 6px;
            }}
            
            QLineEdit {{
                border: 2px solid {ACCENT_COLOR}; 
                border-radius: 12px;
                padding: 6px;
                font-size: 14px;
                background-color: {LINE_EDIT_BG};
                color: {LINE_EDIT_TEXT}; 
            }}
            
            QStatusBar {{ background-color: {PRIMARY_COLOR}; color: {TEXT_COLOR}; border-top: 1px solid {BORDER_COLOR}; padding: 3px; font-style: italic; }}
            QProgressBar {{ border: 2px solid {ACCENT_COLOR}; border-radius: 7px; text-align: center; background-color: {BG_COLOR}; color: {TEXT_COLOR}; }}
            QProgressBar::chunk {{ background-color: {BUTTON_COLOR}; border-radius: 5px; }}
            
            QComboBox {{
                border: 1px solid {ACCENT_COLOR};
                border-radius: 5px;
                padding: 5px;
                background-color: {COMBO_BG_COLOR};
                color: {COMBO_TEXT_COLOR};
            }}
            QComboBox QAbstractItemView {{
                border: 1px solid {ACCENT_COLOR};
                background-color: {COMBO_BG_COLOR};
                selection-background-color: {ACCENT_COLOR};
                color: {COMBO_TEXT_COLOR}; 
            }}
        """
        
    def get_settings_page_style(self):
        
        FONT_FAMILY = f"'{BASE_FONT}', '{BASE_FONT_FALLBACK}', sans-serif;"
        
        if self.settings['theme'] == "dark":
            BG_COLOR = "#2C3E50"      
            TEXT_COLOR = "#F4F6F7"    
            ACCENT_COLOR = "#FF7043" 
            GROUP_BG = "#34495E" 
            CHECK_COLOR = "#FF7043" 
            LINE_EDIT_TEXT = "#F4F6F7" 
            LINE_EDIT_BG = "#2C3E50"   
        else: 
            BG_COLOR = "#F9F9F9"      
            TEXT_COLOR = "#000000"    
            ACCENT_COLOR = "#D32F2F" 
            GROUP_BG = "#FFFFFF" 
            CHECK_COLOR = "#D32F2F"
            LINE_EDIT_TEXT = "#000000"
            LINE_EDIT_BG = "#FFFFFF"


        return f"""
            QWidget#SettingsPage {{ background-color: {BG_COLOR}; font-family: {FONT_FAMILY}; }}
            
            QScrollArea#SettingsScrollArea {{ border: none; background-color: {BG_COLOR}; }}
            QWidget#SettingsContent {{ background-color: {BG_COLOR}; }} 
            
            QLabel, QCheckBox, QRadioButton {{ color: {TEXT_COLOR}; }}
            QLabel#SettingsTitle {{ color: {ACCENT_COLOR}; font-weight: bold; }}
            
            QGroupBox {{ 
                border: 2px solid {ACCENT_COLOR}; 
                border-radius: 10px; 
                margin-top: 15px; 
                padding-top: 15px; 
                color: {ACCENT_COLOR}; 
                font-weight: bold; 
                background-color: {GROUP_BG}; 
            }}
            QGroupBox::title {{ subcontrol-origin: margin; subcontrol-position: top center; padding: 0 5px; }}
            
            QCheckBox::indicator, QRadioButton::indicator {{
                width: 16px;
                height: 16px;
                border: 2px solid {CHECK_COLOR};
                border-radius: 4px;
                background-color: {GROUP_BG};
            }}
            QCheckBox::indicator:checked {{ background-color: {CHECK_COLOR}; }}
            QRadioButton::indicator {{ border-radius: 8px; }}
            QRadioButton::indicator:checked {{ background-color: {CHECK_COLOR}; }}
            
            QLineEdit {{ 
                border: 1px solid {ACCENT_COLOR}; 
                border-radius: 5px; 
                padding: 5px; 
                color: {LINE_EDIT_TEXT}; 
                background-color: {LINE_EDIT_BG};
            }}
            QComboBox {{
                border: 1px solid {ACCENT_COLOR};
                border-radius: 5px;
                padding: 5px;
                background-color: {LINE_EDIT_BG}; 
                color: {LINE_EDIT_TEXT}; 
            }}
            QComboBox QAbstractItemView {{
                background-color: {LINE_EDIT_BG};
                selection-background-color: {ACCENT_COLOR};
                color: {LINE_EDIT_TEXT};
            }}
            
            QListWidget {{
                border: 1px solid {ACCENT_COLOR};
                border-radius: 5px;
                background-color: {LINE_EDIT_BG};
                color: {LINE_EDIT_TEXT};
            }}
            QListWidget::item:selected {{
                background-color: {ACCENT_COLOR};
                color: #FFFFFF;
            }}

            QPushButton#AnimatedButton {{ 
                background-color: {ACCENT_COLOR}; 
                color: #FFFFFF; 
                border: none; 
                padding: 10px 20px; 
                border-radius: 8px; 
                font-weight: bold;
            }}
            QPushButton#AnimatedButton:hover {{ 
                background-color: #A04000;
            }}
            QPushButton#BackButton {{ background-color: #7986CB; color: white; }}
        """

    def get_toolhub_page_style(self):
        FONT_FAMILY = f"'{BASE_FONT}', '{BASE_FONT_FALLBACK}', sans-serif;"

        if self.settings['theme'] == "dark":
            BG_COLOR = "#2C3E50"      
            TEXT_COLOR = "#F4F6F7"    
            ACCENT_COLOR = "#3498DB" 
            GROUP_BG = "#34495E" 
            BUTTON_COLOR = "#2980B9"
            BUTTON_TEXT = "#FFFFFF"
        else: 
            BG_COLOR = "#F9F9F9"      
            TEXT_COLOR = "#000000"    
            ACCENT_COLOR = "#FF7043" 
            GROUP_BG = "#FFFFFF" 
            BUTTON_COLOR = "#FFC0CB"
            BUTTON_TEXT = "#000000"

        return f"""
            QWidget#ToolHubPage {{ background-color: {BG_COLOR}; font-family: {FONT_FAMILY}; }}
            QLabel#ToolHubTitle {{ color: {ACCENT_COLOR}; font-weight: bold; }}
            
            QScrollArea#ToolHubScrollArea {{ border: none; background-color: {BG_COLOR}; }}
            QWidget#ToolHubContent {{ background-color: {BG_COLOR}; }}
            
            QGroupBox#ToolBox {{
                border: 2px solid {ACCENT_COLOR}; 
                border-radius: 10px; 
                margin-top: 15px; 
                padding: 15px; 
                background-color: {GROUP_BG}; 
            }}
            
            QLabel#ToolTitle {{ color: {ACCENT_COLOR}; font-weight: bold; font-size: 16px; }}
            QLabel {{ color: {TEXT_COLOR}; }}
            
            QPushButton#ToolToggleButton {{
                background-color: {BUTTON_COLOR};
                color: {BUTTON_TEXT};
                border: none;
                border-radius: 5px;
                padding: 8px;
                font-weight: bold;
            }}
            QPushButton#ToolToggleButton:checked {{ 
                background-color: #2ECC71; 
                color: white; 
            }}
            
            QPushButton#AnimatedButton {{ 
                background-color: {ACCENT_COLOR}; 
                color: #FFFFFF; 
                border: none; 
                padding: 10px 20px; 
                border-radius: 8px; 
                font-weight: bold;
            }}
            QPushButton#BackButton {{ background-color: #7986CB; color: white; }}
        """

# --- Futtatás ---

if __name__ == "__main__":
    
    class CustomCheckStyle(QApplication):
        def __init__(self, argv):
            super().__init__(argv)
            
            font = QFont(BASE_FONT, 10) 
            font.setStyleStrategy(QFont.StyleStrategy.PreferDefault) 
            self.setFont(font)
            
    app = CustomCheckStyle(sys.argv)
    
    browser_window = GuineaPigBrowser()
    browser_window.show()
    
    sys.exit(app.exec())
