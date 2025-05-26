# Documentação de Requisitos - Campos Customizáveis

## ✅ Requisitos Funcionais

### 1. Tipo de Dado (`type`)
- `string`
- `integer`
- `float`
- `date`
- `boolean`
- `select` (lista de opções)
- `textarea` (texto longo)
- Tipos especiais: `email`, `telefone`, `cpf`, etc.

---

### 2. Validações (`validations`)
- Validação por tipo (ex: número, data válida, etc.)
- Expressões regulares (`regex`)
- Validações condicionais (ex: obrigatório se outro campo for preenchido)

---

### 3. Tamanho Mínimo / Máximo (`minLength`, `maxLength`, `minValue`, `maxValue`)
- Para campos `string` e `textarea`: `minLength`, `maxLength`
- Para campos numéricos: `minValue`, `maxValue`

---

### 4. Campo Obrigatório (`required`)
- `true` ou `false`
- Condicional (ex: obrigatório se outro campo for X)

---

### 5. Texto do Campo
- `label`: Título do campo
- `placeholder`: Texto dentro do input
- `tooltip`: Ajuda exibida ao passar o mouse (opcional)

---

### 6. Tamanho do Campo Input (`inputSize`)
- Ex: `small`, `medium`, `large`
- Ou em unidades: `px`, `%`, `em`

---

### 7. Posição na Tela (`position`)
- Número de ordenação (ex: 1, 2, 3)
- Posição em grid: `row`, `column`
- Seções ou grupos (ex: "Informações Pessoais")

---

### 8. Data da Última Alteração do Schema (`lastUpdated`)
- Formato ISO 8601: `2025-05-25T12:34:00Z`

---

### 9. Valor Padrão (`defaultValue`)
- Definir um valor inicial para o campo

---

### 10. Visibilidade e Controle de Acesso
- `visibleForRoles`: lista de papéis permitidos (ex: `["admin", "editor"]`)
- `editable`: `true` ou `false`

---

### 11. Dependência entre Campos (`dependsOn`)
- Exemplo: só mostrar se `campoA == "sim"`
- Campos condicionais com base em outros

---

## ⚙️ Requisitos Técnicos / Não Funcionais

### 1. Estrutura de Armazenamento (JSON Schema)
```json
{
  "nome": {
    "label": "Nome completo",
    "type": "string",
    "required": true,
    "minLength": 3,
    "maxLength": 100,
    "placeholder": "Digite seu nome",
    "position": 1,
    "inputSize": "large",
    "defaultValue": "",
    "lastUpdated": "2025-05-25T12:34:00Z"
  }
}
