Взаимодействие между Фронтендом (Клиент) и Бэкендом (Сервер) происходит по TCP на localhost:12345. Обмен данными осуществляется посредством JSON-объектов, каждое сообщение завершается символом новой строки (\n).

### **Сообщение Клиент -> Cервер**
* **Запрос списка процессов:** `{"command": "getProcesses"}\n`
* **Запрос на завершение процесса:**    `{"command": "terminateProcess", "pid": <ProcessID_integer>}\n`
*   **Пинг (Keep-Alive):** `{"command": "ping"}\n`
*   **(WIP) Запрос общей загрузки системы:** `{"command": "getSystemLoad"}\n`

### **Сообщения Сервер -> Клиент:**
*   **Успешный ответ на getProcesses:** `{"status": "success", "processes": [{"pid": <int>, "pidParent": <int>, "name": "<string>", "memory": <float_MB>, "cpu": <float_percent>}, ...]}}\n`
*   **Успешный ответ на terminateProcess:** `{"status": "success", "message": "Процесс завершен", "pid": <ProcessID_integer>}\n`
*   **Ошибка при terminateProcess:** `{"status": "error", "message": "<Описание ошибки>", "pid": <ProcessID_integer>}\n`
*   **Ответ на ping:** `{"status": "pong"}\n`
*   **Общая ошибка:** `{"status": "error", "message": "<Описание ошибки>"}\n`
*   **(WIP) Ответ на getSystemLoad:** `{"status": "success", "systemLoad": {"cpu": <float_percent>, "memory": <float_percent_or_MB>}}\n`