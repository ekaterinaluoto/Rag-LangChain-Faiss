# 📘 RAG-система на основе LangChain и FAISS

Проект демонстрирует создание простой Retrieval-Augmented Generation (RAG) системы
с использованием **LangChain**, **FAISS** и **OpenAI Embeddings**.

FAISS используется как высокопроизводительное векторное хранилище
для поиска релевантных фрагментов текста по семантическому сходству.

---

## 🚀 Цель проекта

- Освоить работу с FAISS как векторной базой данных
- Реализовать базовый RAG-пайплайн
- Сравнить подход с FAISS и альтернативными векторными хранилищами
- Подготовить чистый и безопасный проект для GitHub и портфолио

---

## 🧠 Что реализовано

✅ Загрузка текстовых данных  
✅ Разбиение текста на чанки (`RecursiveCharacterTextSplitter`)  
✅ Генерация эмбеддингов через `OpenAIEmbeddings`  
✅ Создание FAISS-векторного индекса  
✅ Поиск релевантных документов по запросу  
✅ Использование найденного контекста для генерации ответа (RAG)  

---

## 🛠 Используемые технологии

| Технология | Назначение |
|-----------|-----------|
| **Python** | Основной язык разработки |
| **LangChain** | Построение RAG-пайплайна |
| **FAISS** | Векторное хранилище и быстрый similarity search |
| **OpenAI Embeddings** | Генерация векторных представлений текста |
| **Jupyter Notebook** | Эксперименты и разработка |

---

## 📂 Структура проекта

```bash
.
├── faiss_clean.ipynb        # Основной ноутбук проекта
├── data/                    # Исходные текстовые данные (опционально)
├── vector_store/            # Локальные FAISS-индексы (игнорируются GitHub)
├── screenshots/             # Скриншоты (опционально)
└── README.md

🔐 Работа с OpenAI API Key

В проекте используется безопасный способ передачи API-ключа.
Ключ не хранится в коде и не попадает в репозиторий.
import os
from getpass import getpass

os.environ["OPENAI_API_KEY"] = getpass("Enter your OpenAI API key: ")
✔ API-ключ вводится вручную
✔ Отсутствуют захардкоженные секреты
✔ GitHub secret scanning не срабатывает
▶ Как запустить проект

1️⃣ Установить зависимости:
pip install langchain faiss-cpu openai tiktoken

(при наличии GPU можно использовать faiss-gpu)

2️⃣ Открыть ноутбук:

faiss_clean.ipynb

в Google Colab или Jupyter Notebook

3️⃣ Ввести OpenAI API key при запросе

4️⃣ Выполнить ячейки последовательно
📎 Пример ключевого кода
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import FAISS

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200
)

documents = splitter.split_documents(raw_docs)

embeddings = OpenAIEmbeddings()

vectordb = FAISS.from_documents(
    documents,
    embeddings
)

🎯 Результат

В рамках проекта:

реализован RAG-подход с использованием FAISS

создан векторный индекс для быстрого поиска

отработан пайплайн embeddings → retrieval → generation

подготовлен чистый GitHub-репозиторий без утечек ключей

Проект может использоваться как основа для:

QA-систем по документам

локальных RAG-ассистентов

сравнения FAISS с ChromaDB, Milvus и др.

👩‍💻 Автор

Ekaterina Luoto
Проект выполнен в рамках обучения и практики работы с LangChain, FAISS и RAG-подходами.
