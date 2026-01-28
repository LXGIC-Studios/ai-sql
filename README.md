# @lxgicstudios/ai-sql

Convert natural language to SQL queries. Just describe what you want.

## Install

```bash
npm install -g @lxgicstudios/ai-sql
```

## Usage

```bash
npx @lxgicstudios/ai-sql "find users who signed up last week"
npx @lxgicstudios/ai-sql "top 10 products by revenue" -d mysql
npx @lxgicstudios/ai-sql "monthly active users trend" -s "users(id,email,created_at,last_login)"
```

## Options

- `-d, --dialect <dialect>` - SQL dialect (default: PostgreSQL)
- `-s, --schema <schema>` - Table schema for context

## Setup

```bash
export OPENAI_API_KEY=sk-...
```

## License

MIT
