# 📚 Tutoriais & Scripts de Automação

Este repositório reúne os **scripts, playbooks e exemplos práticos** que acompanham os tutoriais publicados no meu [blog](https://blog.gabrielkawall.net/blog/).  
A ideia é que este seja um espaço **centralizado**, onde você encontra todo o material complementar dos tutoriais, com tudo pronto para testar, adaptar e usar no seu ambiente.

---

## 🎯 Objetivo
- Facilitar o acesso aos exemplos práticos apresentados nos tutoriais.
- Oferecer **automação pronta para uso** com ferramentas como **Ansible**, **Docker**, entre outras.
- Manter tudo organizado em um só lugar, mas com **separação clara por projeto**.

---

## 📂 Estrutura do Repositório
Cada tutorial possui sua própria pasta dentro do diretório `tutorials/`.  
A estrutura segue o formato:

```bash
tutorials/
├── nome-do-tutorial/
│ ├── arquivos-do-projeto
│ └── README.md
```


### Exemplos
- `tutorials/glpi-deploy/` → Playbook Ansible para instalação e configuração do GLPI.  
- `tutorials/postgres-ha/` → Infraestrutura de alta disponibilidade de PostgreSQL usando Patroni e etcd.  

Dentro de cada pasta há um **README específico**, explicando como executar aquele projeto.

---

## 🛠 Como Usar
1. Escolha a pasta do tutorial que você quer explorar.  
2. Leia o `README.md` dentro da pasta para ver instruções detalhadas.  
3. Rode os scripts no seu ambiente de testes.  

> ⚠️ **Atenção**: os exemplos são educativos. Antes de usar em produção, revise e adapte para sua realidade.

---

## 🔗 Conexão com o Blog
Cada pasta está vinculada a um artigo publicado no blog.  
No `README` de cada tutorial há o link direto para o post correspondente.

👉 Blog: [https://blog.gabrielkawall.net](https://blog.gabrielkawall.net)

---

## 🤝 Contribuições
Sugestões, melhorias e correções são sempre bem-vindas!  
Você pode abrir uma **issue** ou enviar um **pull request**.

---

## 📜 Licença
Todo o conteúdo deste repositório é distribuído sob a licença **GPLv3**.  
Fique à vontade para usar e adaptar nos seus projetos.
