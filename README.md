# Pong

Pong para dois jogadores feito em C# com Windows Forms, como trabalho prático de Programação Orientada a Objetos. Cada um controla uma raquete no mesmo teclado e a partida vai até 5 pontos.

## Como rodar

O jeito mais fácil é baixar o [`Executavel/Pong.exe`](Executavel/Pong.exe) e dar dois cliques. O .NET já vai junto dentro do arquivo, então não precisa instalar nada, só precisa ser Windows de 64 bits. Na primeira vez o Windows pode mostrar o aviso "O Windows protegeu o computador". Aí é só clicar em **Mais informações** e depois em **Executar assim mesmo**.

Para abrir o código, precisa do .NET 8. Como o jogo usa Windows Forms, ele não roda no Linux nem no Mac.

Pelo Visual Studio 2022:

1. Abra o arquivo `Pong/Pong.sln`.
2. Aperte F5.

Ou pelo terminal, com o SDK do .NET 8 instalado:

```
dotnet run --project Pong/Pong/Pong.csproj
```

## Como jogar

- Clique em **Iniciar** e a bola sai para um dos lados.
- Jogador 1 (raquete da esquerda): **W** sobe e **S** desce.
- Jogador 2 (raquete da direita): **seta para cima** e **seta para baixo**.
- Se a bola passar da sua raquete, o outro ganha o ponto e a bola volta para o centro.
- Quem fizer 5 pontos primeiro ganha.
- **Pausar** congela a partida (o botão vira **Continuar**). **Reiniciar** zera o placar e coloca tudo de volta no lugar, aí é só clicar em Iniciar de novo.

## Organização do código

Os arquivos ficam em `Pong/Pong`:

| Arquivo | O que tem |
|---|---|
| `Bola.cs` | posição, velocidade e rebatidas da bola |
| `Raquete.cs` | movimento da raquete e o limite da área de jogo |
| `Jogador.cs` | nome, raquete e pontos de cada jogador |
| `Jogo.cs` | regras, colisões, placar e o estado da partida (`EstadoJogo`) |
| `FormularioPrincipal.cs` | tela, botões, teclado e a thread do jogo |

O jogo roda numa thread separada da tela. A cada 15 ms ela chama o `Jogo.Atualizar()` e pede para a tela se atualizar com `BeginInvoke`. Pausar e reiniciar só mudam o estado do jogo, e quando a janela fecha a thread termina com `Join()`.

## Grupo

- Arthur de Farias Sampaio
- João Pedro Araujo Costa
- Rafael Augusto Guimarães da Silva

Vídeo de apresentação: https://drive.google.com/file/d/1VlXW5fu5k7OcKWnmgKq1KX__Oib9NAGd/view
