# Доверие, конфиденциальность и подпись

[English version](Trust-and-security) · [Главная](Home.ru)

| Уровень | Текущая граница |
| --- | --- |
| Локальные вычисления | Брокер использует настроенный backend; клиент может передать ответы дальше |
| Целостность пакета | ECDSA-подпись манифеста и хеш пакета |
| Подтверждение артефактов релиза | Фиксирует байты опубликованных файлов; само по себе не доказывает сборку из заявленного исходного кода |
| Издатель Windows | Подключение SignPath остаётся планом в [#210](https://github.com/MrAliev/local-ai-toolkit/issues/210); наличие сертификата издателя здесь не подтверждается |

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#CCE4F7"
    primaryTextColor: "#1A1A1A"
    primaryBorderColor: "#2D7FD3"
    lineColor: "#0067C0"
    secondaryColor: "#FAFAFA"
    tertiaryColor: "#F3F3F3"
---
flowchart LR
  source["Проверенный код"] --> build["Доверенная сборка CI"]
  build --> approval["Ручное одобрение подписи"]
  approval --> own["Подпись собственных PE"]
  own --> package["Итоговый ZIP"]
  package --> manifest["Хеш и подпись манифеста"]
  manifest --> verify["Проверка и публикация"]
```

Это **целевой маршрут подписи**, а не доказательство существования подписанного релиза.
Не подписывайте чужие DLL как собственный код. Не меняйте пакет после вычисления
хеша и подписи манифеста.

[Политика подписи](https://mraliev.github.io/local-ai-toolkit/code-signing-policy.ru.html) · [Конфиденциальность](https://mraliev.github.io/local-ai-toolkit/privacy.ru.html) ·
[Проверки публикации](https://mraliev.github.io/local-ai-toolkit/publication.ru.html) · [Приватное сообщение об уязвимости](https://github.com/MrAliev/local-ai-toolkit/blob/main/SECURITY.ru.md).


---

Source: [dedd223a9af7](https://github.com/MrAliev/local-ai-toolkit/tree/dedd223a9af7f332831ff799e0cfcfada8ca782b/docs/wiki). Changes via pull request.
