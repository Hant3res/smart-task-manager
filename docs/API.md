# Smart Task Manager API Documentation

## Models

### TaskItem
- `Id`: int - уникальный идентификатор задачи
- `Title`: string - название задачи
- `Description`: string - описание задачи
- `Priority`: TaskPriority - приоритет задачи
- `CreatedAt`: DateTime - дата создания
- `DueDate`: DateTime? - срок выполнения
- `IsCompleted`: bool - статус выполнения

### TaskPriority Enum
- `Low` - низкий приоритет
- `Medium` - средний приоритет
- `High` - высокий приоритет
- `Critical` - критический приоритет

## Services

### ITaskService Interface
- `AddTask(TaskItem task)` - добавляет новую задачу
- `CompleteTask(int taskId)` - отмечает задачу как выполненную
- `GetPendingTasks()` - возвращает список незавершенных задач
- `GetHighPriorityTasks()` - возвращает задачи с высоким приоритетом
- `SaveTasksToFile(string filePath)` - сохраняет задачи в файл
- `LoadTasksFromFile(string filePath)` - загружает задачи из файла

### TaskAnalyzer
- `AnalyzeTasks()` - анализирует задачи и возвращает отчет
