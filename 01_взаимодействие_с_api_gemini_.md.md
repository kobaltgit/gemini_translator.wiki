# Chapter 1: Взаимодействие с API Gemini


Добро пожаловать в первое руководство по `gemini_translator`! В этой главе мы погрузимся в сердце нашего приложения — то, как оно "разговаривает" с мощным переводчиком Google Gemini.

Представьте, что ваше приложение хочет перевести текст. Само по себе оно не умеет этого делать, но знает, что Google Gemini умеет. Как им общаться? Вот тут-то и появляется `Взаимодействие с API Gemini`!

Думайте о `Взаимодействии с API Gemini` как о вашем личном **"телефонисте"** или **"курьере"**. Когда вы хотите что-то перевести, вы не звоните напрямую в Google. Вместо этого вы даете свою просьбу этому "телефонисту" (нашему `GeminiAPI` клиенту). Он знает, как набрать нужный номер (API-адрес Gemini), как правильно сформулировать ваш запрос (промпт) и отправить его. Затем он терпеливо ждет ответа от Gemini, получает его и доставляет обратно вам в приложение.

**Главная задача** этой части приложения — надежно и безопасно связаться с сервисом Gemini, отправить ваш запрос на перевод и получить ответ.

## Ключевые понятия

Чтобы наш "телефонист" мог выполнять свою работу, ему нужно кое-что знать:

1.  **API Ключ (API Key)**: Это ваш уникальный "секретный код", который дает разрешение приложению общаться с Gemini от вашего имени. Без него Gemini не будет знать, кто вы, и не станет отвечать.
2.  **Настройка API (API Configuration)**: Процесс, при котором ваш "телефонист" получает этот секретный код и готовится к работе, чтобы каждый раз не спрашивать его заново.
3.  **Отправка Запроса (Sending a Request)**: Момент, когда "телефонист" берет ваш текст для перевода, добавляет нужные инструкции (промпт) и отправляет его в Gemini.
4.  **Обработка Ответа и Ошибок (Handling Responses and Errors)**: После отправки запроса, "телефонист" ждет ответа. Это может быть успешный перевод или сообщение об ошибке (например, вы забыли ключ, или у вас закончился "лимит звонков").

## Как это работает на практике?

Давайте посмотрим, как приложение использует эти концепции.

### 1. Где берется API ключ?

Прежде всего, приложению нужен ваш API ключ. Оно ищет его в специальном файле `.env` (который обычно лежит рядом с программой) или вы вводите его в настройках.

Вот как наше приложение читает этот ключ с помощью класса `Settings` из файла `config/settings.py`:

```python
# config/settings.py (упрощенно)
import os
from dotenv import load_dotenv

class Settings:
    def __init__(self):
        # Загружаем переменные из .env файла
        load_dotenv()
        # Получаем API ключ из переменных окружения
        self.GEMINI_API_KEY = os.getenv("GEMINI_API_KEY")

        # Если вы не заменили заглушку, ключ будет None
        if self.GEMINI_API_KEY == "YOUR_API_KEY_HERE":
            self.GEMINI_API_KEY = None

# Создаем единственный экземпляр настроек для всего приложения
settings = Settings()
```

**Пояснение:** Этот код просто загружает ваш API ключ, чтобы другие части приложения могли к нему обратиться. Это как записная книжка у нашего "телефониста", где он хранит важные данные.

### 2. Подготовка "телефониста"

Когда приложение запускается или когда вы меняете API ключ в настройках, наш главный "телефонист" (`gemini_api_client`) должен быть "перенастроен" с новым ключом.

Вот упрощенный вид того, как это происходит в `core/gemini_api.py`:

```python
# core/gemini_api.py (упрощенно)
import google.generativeai as genai # Библиотека для работы с Gemini

class GeminiAPI:
    def __init__(self):
        self.is_configured = False # Пока API не настроено
        self.api_key = None

    def reconfigure(self, api_key: str | None):
        """Настраивает API с новым ключом."""
        self.api_key = api_key
        if self.api_key:
            genai.configure(api_key=self.api_key) # Передаем ключ библиотеке
            self.is_configured = True
            # print("API Gemini успешно сконфигурирован.")
        else:
            self.is_configured = False
            # print("API ключ Gemini не предоставлен.")

# Создаем единственный экземпляр "телефониста" для всего приложения
gemini_api_client = GeminiAPI()
```

**Пояснение:** Метод `reconfigure` — это инструкция для "телефониста": "Вот твой новый секретный код. Используй его для всех будущих звонков!" Он использует библиотеку `google.generativeai` для внутренней настройки.

### 3. Отправка запроса на перевод

После того как "телефонист" настроен, он готов к работе! Когда вы вводите текст для перевода и нажимаете кнопку, приложение вызывает метод `translate_text` у `gemini_api_client`.

```python
# core/gemini_api.py (часть метода translate_text, упрощенно)
# ... внутри класса GeminiAPI ...
    def translate_text(self, prompt: str, model_name: str) -> str | None:
        """Отправляет промпт указанной модели Gemini и возвращает ответ."""
        if not self.is_configured:
            return "Ошибка: API не настроен. Проверьте ключ API в настройках."
        
        try:
            model = genai.GenerativeModel(model_name) # Выбираем модель
            response = model.generate_content(prompt) # Отправляем промпт!
            
            if not response.parts: # Если Gemini ничего не вернул
                return "Ошибка: Запрос был заблокирован из-за настроек безопасности."

            return response.text # Возвращаем полученный перевод
        
        except Exception as e:
            # Обрабатываем различные ошибки (неверный ключ, нет интернета и т.д.)
            return f"Ошибка при связи с API: {e}"
```

**Пояснение:** Это самый важный момент! `translate_text` берет ваш `prompt` (текст и инструкции для перевода), выбирает модель Gemini (например, "gemini-pro") и буквально "звонит" в Gemini. Он ждет ответа и возвращает переведенный текст или сообщение об ошибке.

## Как это выглядит "под капотом"?

Давайте представим весь процесс взаимодействия, когда вы вводите ключ и делаете перевод.

```mermaid
sequenceDiagram
    participant Пользователь
    participant НастройкиПриложения as Окно Настроек (SettingsDialog)
    participant НастройкиМенеджер as Менеджер Настроек (QSettings)
    participant КлиентGeminiAPI as Клиент Gemini API (GeminiAPI)
    participant СервисGemini as Сервис Gemini (Google)

    Пользователь->>НастройкиПриложения: Вводит API ключ
    НастройкиПриложения->>КлиентGeminiAPI: reconfigure(новый ключ)
    КлиентGeminiAPI->>СервисGemini: (Проверяет ключ при первом запросе)
    СервисGemini-->>КлиентGeminiAPI: (Подтверждение)
    НастройкиПриложения->>НастройкиМенеджер: Сохранить ключ и модель
    НастройкиПриложения-->>Пользователь: Закрывает окно, API настроено
    
    Пользователь->>ГлавноеОкно: Вводит текст для перевода
    ГлавноеОкно->>КлиентGeminiAPI: translate_text(промпт, модель)
    КлиентGeminiAPI->>СервисGemini: Отправляет промпт
    СервисGemini-->>КлиентGeminiAPI: Возвращает переведенный текст
    КлиентGeminiAPI-->>ГлавноеОкно: Передает перевод
    ГлавноеОкно-->>Пользователь: Отображает перевод
```

### Код глубже: Где происходит настройка в GUI?

Давайте посмотрим, как окно настроек позволяет вам управлять этим взаимодействием. В файле `gui/settings_dialog.py` находится диалоговое окно, где вы вводите API ключ.

```python
# gui/settings_dialog.py (очень упрощенно)
from PyQt6.QtWidgets import QDialog, QLineEdit, QPushButton, QComboBox, QMessageBox
# Импортируем наш единственный экземпляр клиента GeminiAPI
from core.gemini_api import gemini_api_client 
# Импортируем функцию для перевода строк в UI
from gui.translations import _ 

class SettingsDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.setWindowTitle(_("settings_dialog_title"))
        
        self.api_key_edit = QLineEdit() # Поле для ввода ключа
        self.test_connection_button = QPushButton(_("test_connection_button")) # Кнопка "Проверить"
        self.model_combo = QComboBox() # Выбор модели

        # ... Здесь подключаются сигналы к слотам ...
        self.test_connection_button.clicked.connect(self._populate_models)

    def _populate_models(self):
        """Загружает список моделей с помощью введенного ключа."""
        api_key = self.api_key_edit.text()
        if not api_key:
            QMessageBox.warning(self, _("api_key_missing_warning_title"), _("api_key_missing_warning_text"))
            return

        # Временный клиент используется для проверки ключа,
        # чтобы не менять основной до подтверждения.
        temp_client = type(gemini_api_client)() 
        temp_client.reconfigure(api_key) # Настраиваем временного "телефониста"
        models = temp_client.get_available_models() # Пробуем получить модели

        self.model_combo.clear()
        if models:
            self.model_combo.addItems(models) # Добавляем модели в список
            QMessageBox.information(self, _("success_title"), _("models_loaded_status", len(models)))
        else:
            self.model_combo.addItem(_("failed_to_load_models"))
            QMessageBox.critical(self, _("error_loading_models_title"), _("models_load_error_status"))

    def accept(self):
        """Вызывается при нажатии 'OK' в окне настроек."""
        new_api_key = self.api_key_edit.text()
        # ... здесь сохраняются настройки в QSettings ...
        
        # САМОЕ ВАЖНОЕ: Перенастраиваем ГЛОБАЛЬНЫЙ клиент API с новым ключом!
        gemini_api_client.reconfigure(new_api_key)

        QMessageBox.information(self, _("settings_saved_info_title"), _("settings_saved_info_text"))
        super().accept() # Закрываем диалог
```

**Пояснение:**
*   Когда вы вводите ключ, и нажимаете кнопку "Проверить соединение", метод `_populate_models` пытается "настроить" временного "телефониста" с этим ключом и запросить у Gemini список доступных моделей. Если это удается, значит, ключ, скорее всего, рабочий.
*   Когда вы нажимаете "OK", метод `accept` **сохраняет** ваш ключ и выбранную модель, а затем **перенастраивает** нашего основного, глобального "телефониста" (`gemini_api_client`) с новым ключом. Это гарантирует, что все последующие запросы на перевод будут использовать правильный ключ.

## Итог

В этой главе мы узнали, что:
*   `Взаимодействие с API Gemini` — это мост между вашим приложением и сервисом Google Gemini.
*   Центральным компонентом является класс `GeminiAPI`, который выступает в роли "телефониста" или "курьера".
*   Для работы ему нужен ваш API ключ, который загружается через `Settings` и может быть введен/проверен в окне настроек приложения.
*   Именно `GeminiAPI` отправляет ваши запросы на перевод в Google и получает ответы, обрабатывая при этом возможные ошибки.

Теперь, когда мы понимаем, как приложение "общается" с внешним миром, в следующей главе мы рассмотрим, как выглядит и работает [Главное Окно Приложения](02_главное_окно_приложения_.md) — то, с чем вы будете взаимодействовать напрямую.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)