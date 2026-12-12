# Crônicas da Névoa — RPG de terminal

RPG de terminal em Python, feito para estudar orientação a objetos: classes de personagem e inimigo, combate por turnos e exploração aleatória.

## Como jogar

```bash
python main.py
```

Você cria seu personagem e escolhe o que fazer no menu:

1. **Explorar** — entra na floresta coberta pela névoa e segue pela trilha. No caminho pode aparecer um Goblin, um Lobo ou um baú, escolhido aleatoriamente.
2. **Ver status** — mostra vida, mana, ataque, defesa, ouro e XP do personagem.
3. **Sair** — encerra o jogo.

Ao encontrar um inimigo, você pode atacar ou fugir. No combate, personagem e inimigo trocam golpes até um dos dois cair.

## Conceitos estudados

- Classes e objetos (`Personagem`, `Inimigo`)
- Métodos (`receber_dano`, `mostrar_status`, `esta_vivo`)
- Dicionários para guardar os encontros
- Aleatoriedade com `random.choice`
- Laços e condicionais para o menu e o combate

## Estado do projeto

O que já funciona:

- [x] Criação do personagem
- [x] Menu principal
- [x] Exploração com encontro aleatório
- [x] Combate por turnos
- [x] Tela de status

O que falta:

- [ ] Usar a defesa no cálculo do dano
- [ ] Fugir do combate
- [ ] Recompensa ao encontrar o baú (ouro e XP)
- [ ] Subir de nível e recuperar vida
