

# 1. Script básico para coletar estatísticas de uma tabela específica

```sql
BEGIN
  DBMS_STATS.GATHER_TABLE_STATS(
    ownname => 'SEU_SCHEMA',       -- substitua pelo seu schema
    tabname => 'SUA_TABELA',       -- substitua pela tabela desejada
    estimate_percent => DBMS_STATS.AUTO_SAMPLE_SIZE,
    method_opt => 'FOR ALL COLUMNS SIZE AUTO',  -- cria histogramas quando necessário
    cascade => TRUE,               -- também coleta estatísticas dos índices
    no_invalidate => DBMS_STATS.AUTO_INVALIDATE
  );
END;
/
```

---

# 2. Script para coletar estatísticas de todo o schema

```sql
BEGIN
  DBMS_STATS.GATHER_SCHEMA_STATS(
    ownname => 'SEU_SCHEMA',
    estimate_percent => DBMS_STATS.AUTO_SAMPLE_SIZE,
    method_opt => 'FOR ALL COLUMNS SIZE AUTO',
    cascade => TRUE,
    no_invalidate => DBMS_STATS.AUTO_INVALIDATE
  );
END;
/
```

---

# 3. Script para coletar estatísticas de todo o banco de dados

```sql
BEGIN
  DBMS_STATS.GATHER_DATABASE_STATS(
    estimate_percent => DBMS_STATS.AUTO_SAMPLE_SIZE,
    method_opt => 'FOR ALL COLUMNS SIZE AUTO',
    cascade => TRUE,
    no_invalidate => DBMS_STATS.AUTO_INVALIDATE
  );
END;
/
```

---

# 4. Coleta incremental (útil para tabelas particionadas grandes)

Oracle permite coletar estatísticas incrementais para tabelas particionadas, coletando estatísticas somente para as partições modificadas, reduzindo o tempo de coleta.

Para ativar:

```sql
BEGIN
  DBMS_STATS.SET_TABLE_PREFS(
    ownname => 'SEU_SCHEMA',
    tabname => 'SUA_TABELA_PARTICIONADA',
    pname => 'INCREMENTAL',
    pvalue => 'TRUE'
  );
END;
/
```

Depois, ao rodar a coleta normal, o Oracle usa coleta incremental para essa tabela.

---

# 5. Sobre Histogramas

* Histogramas ajudam o otimizador a entender a distribuição dos dados em colunas.
* São importantes para colunas com dados **não uniformes** (ex: valores muito concentrados em poucos valores, ou valores muito dispersos).
* O Oracle pode criar histogramas automaticamente com o parâmetro `method_opt => 'FOR ALL COLUMNS SIZE AUTO'`.
* Mas histogramas aumentam o custo da coleta e tamanho das estatísticas, por isso use com cuidado.

Você também pode coletar histogramas manualmente, por exemplo:

```sql
EXEC DBMS_STATS.GATHER_TABLE_STATS(
  ownname => 'SEU_SCHEMA',
  tabname => 'SUA_TABELA',
  method_opt => 'FOR COLUMNS SIZE 254 SUA_COLUNA'
);
```

---

