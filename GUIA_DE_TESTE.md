# Guia Rápido de Teste - Fifty v1.08

## 🔐 Credenciais de Acesso

Todos os usuários utilizam a mesma senha: **123456**

### Usuários Premium

| Nome | Email | CRECI |
|------|-------|-------|
| Ana Silva | ana.silva@example.com | 12345-F |
| Carlos Mendes | carlos.mendes@example.com | 23456-F |
| Mariana Costa | mariana.costa@example.com | 34567-F |

### Usuários Free

| Nome | Email | CRECI |
|------|-------|-------|
| Roberto Santos | roberto.santos@example.com | 45678-F |
| Juliana Oliveira | juliana.oliveira@example.com | 56789-F |

---

## 🎯 Fluxos de Teste Principais

### 1. Gerenciar Propostas Recebidas (Premium)

**Login:** ana.silva@example.com

**Passos:**
1. Após login, clique no menu hambúrguer (☰)
2. Selecione "Meus Negócios"
3. Veja a seção "Minhas Oportunidades Publicadas"
4. Encontre a oportunidade "Apartamento 3 quartos em Moema"
5. Veja a proposta recebida de Carlos Mendes
6. Observe os detalhes do produto oferecido
7. Clique em "Aceitar" ou "Recusar"
8. Veja a atualização do status

**Resultado Esperado:** A proposta deve mudar de status e o corretor deve ser notificado.

---

### 2. Oferecer Produto para Oportunidade (Premium)

**Login:** carlos.mendes@example.com

**Passos:**
1. Após login, vá para "Fórum de Oportunidades"
2. Procure por oportunidades do tipo "Comprar"
3. Encontre uma oportunidade de interesse
4. Clique no botão "Oferecer Produto"
5. Selecione um produto do seu portfólio
6. Confirme o envio
7. Vá para "Meus Negócios"
8. Veja sua proposta na seção "Minhas Manifestações de Interesse"

**Resultado Esperado:** A proposta deve aparecer como "Aguardando Resposta".

---

### 3. Manifestar Interesse com Cliente (Premium)

**Login:** mariana.costa@example.com

**Passos:**
1. Após login, vá para "Fórum de Oportunidades"
2. Procure por oportunidades do tipo "Vender"
3. Encontre uma oportunidade de interesse
4. Clique no botão "Tenho Cliente"
5. Confirme o interesse
6. Vá para "Meus Negócios"
7. Veja sua manifestação na seção "Minhas Manifestações de Interesse"

**Resultado Esperado:** O interesse deve ser registrado e aparecer como "Aguardando Resposta".

---

### 4. Adicionar Produto com Tipo de Transação (Premium)

**Login:** Qualquer usuário premium

**Passos:**
1. Após login, clique no menu hambúrguer (☰)
2. Selecione "Meus Produtos"
3. Clique em "+ Adicionar Produto"
4. Preencha os campos:
   - Título
   - Descrição
   - Estado e Cidade
   - Bairro (opcional)
   - Valor
   - **Tipo de Transação:** Selecione "Vender" ou "Alugar"
5. Clique em "Adicionar Produto"

**Resultado Esperado:** O produto deve ser adicionado com o tipo de transação especificado.

---

### 5. Testar Limitações do Plano Free

**Login:** roberto.santos@example.com

**Passos:**
1. Após login, vá para "Meus Produtos"
2. Tente adicionar mais de 3 produtos
3. Vá para "Fórum de Oportunidades"
4. Tente publicar mais de 3 oportunidades
5. Tente manifestar interesse em mais de 6 oportunidades
6. Vá para "Meus Negócios"
7. Tente aceitar uma proposta (se houver)

**Resultado Esperado:** O sistema deve bloquear as ações e sugerir upgrade para Premium.

---

## 📊 Dados Pré-Cadastrados

### Oportunidades no Fórum

1. **Apartamento 3 quartos em Moema** (Ana Silva)
   - Tipo: Comprar
   - Orçamento: R$ 2.000.000
   - 1 proposta recebida

2. **Casa com piscina em Alphaville** (Carlos Mendes)
   - Tipo: Comprar
   - Orçamento: R$ 3.500.000
   - 1 proposta recebida

3. **Cobertura Duplex Jardins** (Mariana Costa)
   - Tipo: Vender
   - Orçamento: R$ 5.000.000

4. **Terreno comercial Barra Funda** (Roberto Santos)
   - Tipo: Comprar
   - Orçamento: R$ 1.200.000

5. **Apartamento para família grande** (Juliana Oliveira)
   - Tipo: Alugar (Inquilino)
   - Orçamento: R$ 8.000

### Produtos Cadastrados

Cada usuário possui pelo menos 1 produto cadastrado com tipo de transação definido.

---

## ✅ Checklist de Validação

- [ ] Login com usuário Premium funciona
- [ ] Login com usuário Free funciona
- [ ] Visualizar propostas recebidas (Premium)
- [ ] Aceitar proposta (Premium)
- [ ] Recusar proposta (Premium)
- [ ] Oferecer produto para oportunidade (Premium)
- [ ] Manifestar interesse com cliente (Premium)
- [ ] Adicionar produto com tipo de transação
- [ ] Visualizar detalhes do produto na proposta
- [ ] Status da proposta atualiza corretamente
- [ ] Limitações do plano Free funcionam
- [ ] Mensagem de upgrade aparece para usuários Free
- [ ] Cancelar interesse funciona
- [ ] Fórum exibe oportunidades corretamente
- [ ] Filtros de busca funcionam

---

## 🐛 Problemas Conhecidos

Nenhum problema conhecido nesta versão. Se encontrar algum bug, por favor reporte.

---

## 💡 Dicas de Teste

1. **Teste com múltiplos usuários:** Abra o link em abas anônimas diferentes para simular múltiplos corretores
2. **Verifique as notificações:** Preste atenção nas mensagens de sucesso/erro
3. **Teste os limites:** Tente ultrapassar os limites do plano Free para validar as restrições
4. **Navegue entre páginas:** Certifique-se de que os dados persistem ao navegar
5. **Teste responsividade:** Abra em diferentes tamanhos de tela

---

**Boa sorte com os testes! 🚀**




### 6. Adicionar Produto com Detalhes Completos (Premium)

**Login:** Qualquer usuário premium

**Passos:**
1. Após login, clique no menu hambúrguer (☰)
2. Selecione "Meus Produtos"
3. Clique em "+ Adicionar Produto"
4. Preencha os campos:
   - Título
   - Descrição
   - **Tipo de Transação:** Selecione "Vender", "Alugar" ou "Vender ou Alugar"
   - **CEP:** Digite um CEP válido (ex: `01001-000`)
   - **Verifique:** Os campos Rua, Bairro, Cidade e Estado devem ser preenchidos automaticamente.
   - **Número:** Preencha o número (opcional).
   - **Valor:** Digite um valor.
   - **Tipo de Valor:** Selecione "Venda" ou "Aluguel Mensal".
   - Outros campos (Tipo, Quartos, Vagas, Status) conforme desejar.
5. Clique em "Adicionar Produto"
6. Vá para "Meus Produtos" e verifique se o produto foi adicionado com as novas etiquetas visuais (ex: `<a venda>`, `<para alugar>`, `<vende/aluga>`).

**Resultado Esperado:** O produto deve ser adicionado com todos os detalhes, incluindo endereço completo e tipo de valor, e as etiquetas visuais devem aparecer na listagem.

---

### 7. Testar Botões Fixos de Navegação (Login Necessário)

**Login:** Qualquer usuário (Premium ou Free)

**Passos:**
1. Após login, observe o canto inferior direito da tela.
2. **Botão do Fórum:** Clique no botão com o ícone de comentários (`<i class="fas fa-comments"></i>`).
3. **Verifique:** Você deve ser redirecionado para a página do Fórum de Oportunidades.
4. **Sino de Notificações:** Clique no botão com o ícone de sino (`<i class="fas fa-bell"></i>`).
5. **Verifique:** Você deve ser redirecionado para a seção "Meus Negócios" do seu perfil.
6. **Contador de Notificações:** Se houver propostas pendentes ou mensagens não lidas, o badge vermelho no sino deve exibir a contagem.

**Resultado Esperado:** Os botões devem funcionar corretamente, redirecionando para as páginas esperadas, e o contador de notificações deve refletir as atividades pendentes.

---

## ✅ Checklist de Validação (Atualizado)

- [ ] Login com usuário Premium funciona
- [ ] Login com usuário Free funciona
- [ ] Visualizar propostas recebidas (Premium)
- [ ] Aceitar proposta (Premium)
- [ ] Recusar proposta (Premium)
- [ ] Oferecer produto para oportunidade (Premium)
- [ ] Manifestar interesse com cliente (Premium)
- [ ] Adicionar produto com tipo de transação
- [ ] Visualizar detalhes do produto na proposta
- [ ] Status da proposta atualiza corretamente
- [ ] Limitações do plano Free funcionam
- [ ] Mensagem de upgrade aparece para usuários Free
- [ ] Cancelar interesse funciona
- [ ] Fórum exibe oportunidades corretamente
- [ ] Filtros de busca funcionam
- [ ] **NOVO:** Adicionar produto com CEP e autocompletar endereço
- [ ] **NOVO:** Adicionar produto com tipo de valor (Venda/Aluguel Mensal)
- [ ] **NOVO:** Produtos exibem etiquetas visuais de transação
- [ ] **NOVO:** Botão fixo do Fórum funciona
- [ ] **NOVO:** Botão fixo de Notificações funciona
- [ ] **NOVO:** Contador de notificações no sino funciona
- [ ] **NOVO:** Botões fixos aparecem/desaparecem com login/logout

---

## 🐛 Problemas Conhecidos (Atualizado)

- **RESOLVIDO:** Modal 'Adicionar Oportunidade' não aparecia ao clicar no botão. Agora abre corretamente o `add-demand-modal`.
- **RESOLVIDO:** Problema na postagem de oportunidades. Array `proposals` agora é inicializado corretamente.
- **RESOLVIDO:** Problema no envio de mensagens para corretores aceitos (funcionalidade Premium).

Nenhum problema conhecido nesta versão. Se encontrar algum bug, por favor reporte.

