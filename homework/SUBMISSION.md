# Submission

## Ссылка на репозиторий с заданием

- Repo URL: https://github.com/xxxxxzzzz-n/rag-homework

## Автор

- ФИО: Запорожец Анастасия Аолександровна

## Комментарий

Реализован учебный RAG на датасете AG News (новости по 4 категориям).
Pipeline: данные → чанки → TF-IDF индекс → retrieval (cosine) → demo-ответ с источниками → Streamlit UI.

- Данные: 1200 записей в datasets.json, 1226 чанков после нарезки.
- Поиск: TF-IDF + cosine similarity, top-k с doc_id и score.
- Demo-режим: ответ только из найденных чанков; на вопрос не по данным — честный отказ.
- Тесты: 11 штук (chunking + retrieval), все проходят.
- Документация: doc/ (idea, vision, conventions, tasklist, workflow, DATA), IMPROVEMENTS.md.
- Улучшения: описаны направления (embeddings, LLM, hybrid search, векторная БД).
