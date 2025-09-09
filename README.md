# Termux Exploid

Versão **profissional e automática** de exploit para **Samsung J4+ (msm8917, armeabi-v7a)** rodando direto no Termux, mesmo sem USB, SD ou internet.  

O **exploid.img** é usado diretamente pelo script, sem necessidade de conversão Base64.

---

## **Funcionalidades**

- Executa automaticamente **Dirty COW** e **Binder UAF**  
- Detecta root e realiza **backup do boot original**  
- Grava `exploid.img` e restaura automaticamente em caso de falha  
- Barras de progresso coloridas e alertas sonoros (`\a`)  
- TMUX com 4 abas automáticas:  
  1. Script principal  
  2. Log Dirty COW  
  3. Log Binder UAF  
  4. Log geral (backup + flash)  
- **Um clique**: tudo rodando automático no Termux  
- **Sem USB, SD ou internet**  

---

## **Estrutura do repositório**

