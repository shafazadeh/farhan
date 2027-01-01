# برهان

این مخزن کد و مستندات پروژه را نگه می‌دارد. این صفحه درگاه مطالعه است؛ تعریف محصول، قواعد و جزئیات معماری در اسناد مرجع زیر قرار دارند.

## مسیر پیشنهادی مطالعه

1. [تعریف محصول](docs/product.md): مسئله، اهداف، مخاطبان، محدوده و موارد باز.
2. [معماری کلان](docs/architecture.md) و [ساختار مخزن](docs/project-structure.md): جهت معماری و وضعیت مشاهده‌شدهٔ مسیرها.
3. [محرمانگی](docs/privacy.md) و [معماری مفهومی RAG](docs/rag-architecture.md): مرزهای داده، منابع و ارزیابی.
4. [راهنمای توسعه](docs/development.md)، [قواعد Agent](AGENTS.md) و [راهنمای ADR](docs/adr/README.md): شیوهٔ همکاری و ثبت تصمیم.

## اسناد مرجع

| موضوع | مرجع اصلی |
|---|---|
| اصول الزام‌آور پروژه | [Constitution](.specify/memory/constitution.md) |
| محصول و محدوده | [docs/product.md](docs/product.md) |
| معماری نرم‌افزار | [docs/architecture.md](docs/architecture.md) |
| معماری RAG | [docs/rag-architecture.md](docs/rag-architecture.md) |
| ساختار و وضعیت مسیرها | [docs/project-structure.md](docs/project-structure.md) |
| حریم خصوصی و داده | [docs/privacy.md](docs/privacy.md) |
| توسعه و تست | [docs/development.md](docs/development.md) |
| همکاری Agent | [AGENTS.md](AGENTS.md) |
| تصمیمات معماری | [docs/adr/README.md](docs/adr/README.md) |

هر موضوع یک مرجع اصلی دارد. برای جلوگیری از اختلاف نسخه، صفحات دیگر باید به مرجع همان موضوع پیوند دهند و متن کامل آن را تکرار نکنند.

## وضعیت مخزن

ساختار فعلی Repository بخشی از مستندات است، اما وجود یک پوشه به‌تنهایی به معنای عملیاتی‌بودن مسئولیت آن نیست. برای دیدن تفاوت میان وضعیت موجود و مسئولیت هدف، [ساختار Repository](docs/project-structure.md) را بخوانید.
