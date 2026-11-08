# Presidio Analyzer с русской моделью spaCy (эпизод 42, presidio_anonymizer).
# Базовый образ по умолчанию рассчитан на английский: русский добавляется моделью ru_core_news_md и файлом настроек analyzer_ru.yaml.
# Автор образ на живом сервере не собирал: имена переменных NLP/ANALYZER_CONF_FILE и путь к конфигу сверьте с официальной документацией Presidio
# (https://microsoft.github.io/presidio/analyzer/languages), версию spaCy и модели закрепите после первой сборки.
FROM mcr.microsoft.com/presidio-analyzer:latest
RUN python -m spacy download ru_core_news_md
COPY analyzer_ru.yaml /usr/bin/presidio-analyzer/conf/analyzer_ru.yaml
ENV ANALYZER_CONF_FILE=/usr/bin/presidio-analyzer/conf/analyzer_ru.yaml
