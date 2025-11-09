# Metodos

### Alguns Exercicios Familiares:

Na aula de Hoje, Vamos Rever alguns dos exercicios das aulas anteriores, porem aplicando os principios da modularisação e do uso dos metodos



------------------------------------------------------------------



Reservamos 3 Exercícios onde vocês vão aplicar tudo o que foi ensinado até o momento.

# Exercício de Numero 1 (Jogo da tabuada)

Jogo da Tabuada (Loop for)

Objetivo: Este é um desafio de tabuada. Você escolherá um número e o programa perguntará a tabuada dele, do 1 ao 9. Você tem um limite de erros.

Usamos for porque sabemos exatamente quantas vezes o loop deve rodar (9 vezes, uma para cada item da tabuada).

Regra: Serão tolerados no máximo 4 erros (ou seja, você precisa de 5 acertos para vencer).

Código:

     using System;

    namespace JogoDaTabuada
    {
    class Program
    {

        static int seunumero, resposta, acertos = 0;

  
        /// Método Principal (Ponto de Entrada)

        public static void Main(string[] args)
        {
            string resposta = "";
            // quais os tres metodos que devemos chamar para apresentar, executar e mostrar o resultado do jogo?


    
            Console.WriteLine(/* aqui deve conter um método que possui retorno de string*/);
            Console.WriteLine("\nPressione Enter para sair...");
            Console.ReadLine();
        }


        /// Procedimento para dar boas-vindas e pedir o número da tabuada.

        private static void ApresentarJogo()
        {
            // Mensagem de boas-vindas
            Console.WriteLine("Bem-vindo ao Jogo da Tabuada!");
            Console.WriteLine("Escreva um numero qualquer (dica: não escreva numeros muito grandes)");

            seunumero = int.Parse(Console.ReadLine());
            Console.WriteLine($"Ok! Vamos testar a tabuada do {seunumero}. Você pode errar no máximo 4 vezes.");
        }


        /// Procedimento que contém o loop principal do jogo.

        private static void ExecutarRodadas()
        {
            // repetição usando for. A taboada vai de 1 a 9.
            
            //  A variável 'i' deve ser menor ou igual a 9
            for (int i = 1; i <= 9; i++)
            {
                // exibir qual numero deve ser digitado
                Console.Write($"Quanto é {seunumero} x {i}? ");
                resposta = int.Parse(Console.ReadLine());

                //  O operador é '==' e a verificação é contra (seunumero * i)
                if (resposta == (seunumero * i))
                {
                    acertos++;
                    Console.WriteLine("Correto!");
                }
                else
                {
                    Console.WriteLine($"Incorreto. A resposta era {seunumero * i}.");
                }
            }
        }


        /// Procedimento para verificar a pontuação e declarar vitória ou derrota.
        private static string MostrarResultado(/*qual deve ser o tipo do parametro? (dica, preste anteção em qual o tipo do método*/ resposta)
        {
            Console.WriteLine("--- Jogo Terminado ---");
            Console.WriteLine($"Você acertou {acertos} de 9.");

            //  Se o total é 9 e o limite de erros é 4, precisa de 5 acertos (>= 5)
            if (acertos >= 5)
            {
                resposta = "Parabens, você ganhou!";
            }
            else
            {
                resposta = "Você perdeu, mais sorte da próxima vez!";
            }

            return /*qual variavel devemos retornar?*/
        }
    }
}

# Exercício de Numero 2 (Adivinhação)

Objetivo: O computador sorteará um número de 1 a 9. O usuário deve adivinhar qual é. O jogador tem no máximo 5 TENTATIVAS. Se acertar, vence. Se errar 5 vezes, perde.

Usamos do-while porque o usuário deve jogar pelo menos uma vez antes de verificarmos a condição de parada.

Código:

         using System;

    namespace JogoAdivinhacao
    {
    class Program
    {
        // --- Variáveis Estáticas do Jogo ---
        static int numerosorteio, resposta, tentativas = 0;
        static bool acertou = false;


        /// Método Principal (Ponto de Entrada)

        public static void Main(string[] args)
        {
            // Chama os procedimentos em ordem
            InicializarJogo(); /*Esse metodo possui nome definido, porem não foi encontrado, onde ele está?*/
            ExecutarLoopDoJogo(); /*Esse metodo possui nome definido, porem não foi encontrado, onde ele está?*/

            Console.WriteLine("\nPressione Enter para sair...");
            Console.ReadLine();
        }


        /// Procedimento para preparar o jogo, mostrar a intro e sortear o número.

        private static void /*qual deve ser o nome desse metodo?*/()
        {
            Console.WriteLine("Bem-vindo ao Jogo de Adivinhação (1-9)!");
            Console.WriteLine("Você tem 5 tentativas para acertar o número.");

            // Gerador de números aleatórios
            numerosorteio = new Random().Next(1, 10); // Gera um número entre 1 e 9
        }


        /// Procedimento que contém o loop principal 'do-while' do jogo.
    
        private static void /*qual deve ser o nome desse metodo?*/()
        {
            // ele executa a repetição pelo menos uma vez
            do
            {
                Console.WriteLine($"Tentativa {tentativas + 1} de 5. Qual número foi sorteado?");
                resposta = int.Parse(Console.ReadLine());

                //  se a resposta for igual ao numero sorteado
                if (resposta == numerosorteio)
                {
                    acertou = true;
                }

                // verificação das condições de vitória ou derrota
                if (acertou == true)
                {
                    Console.WriteLine("Resposta correta! Parabens, você ganhou!");
                }
                
                //  A 5ª tentativa ocorre quando 'tentativas' é 4 (pois começa em 0)
                else if (tentativas == 4) 
                {
                    Console.WriteLine($"Número de tentativas esgotadas. Você perdeu! O número era {numerosorteio}.");
                    // (Correção Lógica): Incrementamos aqui para que a condição do 'while' (tentativas < 5)
                    // se torne falsa e o jogo realmente acabe.
                    tentativas++;
                }
                
                // caso contrario, ele não acertou e ainda tem tentativas
                else
                {
                    Console.WriteLine("Resposta incorreta. Tente novamente!");
                    tentativas++;
                }


            // 1. Ele NÃO pode ter acertado (acertou == false)
            // 2. Ele PRECISA ter menos de 5 tentativas (tentativas < 5)
            } while (acertou == false && tentativas < 5);
        }
    }
}
 

# Exercício de Numero 3 (RPG)

Você é um guerreiro que precisa recuperar o tesouro em um calabouço você se depara com um dragão enorme, e logo atraz dele, muitas moedas de ouro, diamantes e rubys. O dragão se posiciona para iniciar o combate.

Regras do jogo:

A cada turno você escolhe uma ação para fazer

você pode atacar o dragão com a espada, causando 5 de dano no dragão você pode defender, evitado metade do dano caso o dragão ataque você pode usar um pergaminho de luz, que causa 40 de dano no dragão mas você possui 5 pergaminhos você Pode prever um golpe e esquivar, evitando tomar dano do dragão caso ele ataque, porem se o dragão não atacar, você perde 2 de dano de ataque de sua espada você pode meditar para aumentar o dano da sua espada em +5 permanentemente

o dragão toma uma iniciativa junto com você, ele pode escolher as seguintes ações

ele pode te atacar, causando 8 de dano ele pode carregar uma bola de fogo, caso ele te acerte ele causa 20 de dano, caso ele erre, ele toma o dobro de dano permanentemente (pode ser aplicado inumeras vezes) ele pode descançar para recuperar 10 de vida ele pode ele pode se defender, evitando metade do dano ele tem uma pequena chance de fugir de medo (10% de chance)

A partir daqui a escolha é sua, tem coragem de enfrentar o dragão?


    using System;

    namespace DragonManiaRPG
          {
    class Program
    {
        // --- ESTADO DO JOGO (Variáveis Estáticas) ---
        // Vida e ataques do jogador e dragão
            static int suaVida = 100, seuDano = 5, vidaDragao = 300, danoDragao = 8;

        // Multiplicador de dano no dragão
        static int multiplicadorDanoDragao = 1;

        // Ação do dragão (aleatoria)
        static Random rnd = new Random();

        // Mais ações
        static int seuAtaque = 0, ataqueDragao = 0, contadorPergaminho = 5, danoPergaminho = 40;

        // Ações do turno
        static bool voceAtacou = false, voceDefendeu = false, voceEsquivou = false, voceMeditou = false;
        static bool dragaoAtacou = false, dragaodefendeu = false, dragaoCarregouFogo = false, dragaoFugiu = false;



        /// Método principal que inicia o jogo.
        /// 
        public static void Main(string[] args)
        {
            Intriducao();


            // Inicia o loop principal da batalha
            GameLoop();


            Console.WriteLine("Pressione Enter para fechar...");
            Console.ReadLine();
        }



        /// Loop principal da batalha. (obs: todo o exercicio deve ser feito aqui, dentro do metodo GameLoop, o restante do codigo ja esta pronto, basta apenas chamar os metodos corretos nos lugares certos)
        public static void GameLoop()
        {
            do
            {

                // Reseta flags e mostra status
                ResetTurnFlags();
                ShowStatus();

                // Qual o metodo para a ação do jogador e do dragão?


                // O dragão só age se ainda estiver vivo
                if (vidaDragao > 0)
                {
                    // qual o nome do metodo para a ação do dragão?

                }

                // qual metodo para resolver o turno?

                // Pausa para o próximo turno, se a batalha continuar (dragão e jogador vivos)
                if (suaVida > 0 && vidaDragao > 0 && !dragaoFugiu)
                {
                    Console.WriteLine("Pressione Enter para o próximo turno...");
                    Console.ReadLine();
                }

                //  A batalha continua enquanto ambos estiverem vivos e o dragão não fugir
            } while (suaVida > 0 && vidaDragao > 0 && !dragaoFugiu);

            // Qual o metodo que mostra o fim do jogo?

        }


        /// Mostra a introdução e a primeira escolha do jogador.

        private static void Intriducao()
        {
            Console.WriteLine("DRAGON MANIA!");
            Console.WriteLine("");
            Console.WriteLine("Você ousa enfrentar o dragão feroz");

            // Sua ação inicial
            Console.WriteLine("digite 1 para enfrentar o dragão");
            Console.WriteLine("digite 2 fugir");

            // Primeira escolha
            string escolhaInicialStr = Console.ReadLine();

            // Se for digitar 1 (enfrentar o dragão) iniciar a batalha
            if (escolhaInicialStr == "1")
            {
                Console.WriteLine("Vá em frente guerreiro! enfrente o temivel dragão");
            }
            else // Caso o contrario, o dragão evita sua fuga e te ataca
            {
                Console.WriteLine("Neste momento, o dragão percebe que você não quer enfrenta-lo. Inconformado ele parte para cima, te atacando");
                Console.WriteLine("Você tomou 8 de dano");
                suaVida -= danoDragao;
            }
        }


        /// Reseta todas as flags de ação no início de cada turno.
        private static void ResetTurnFlags()
        {
            seuAtaque = 0;
            ataqueDragao = 0;
            voceAtacou = false;
            voceDefendeu = false;
            voceEsquivou = false;
            voceMeditou = false;
            dragaoAtacou = false;
            dragaodefendeu = false;
            dragaoCarregouFogo = false;
        }


        /// Mostra o "Heads-Up Display" (HUD) com o status atual.
        private static void ShowStatus()
        {
            Console.WriteLine("======================================");
            Console.WriteLine("Escolha sua ação:\n1 = Atacar com espada\n2 = Defender\n3 = Usar Pergaminho ({0} restantes)\n4 = Esquivar\nQualquer outra tecla = Meditar", contadorPergaminho);
            Console.WriteLine("--------------------------------------");
            Console.WriteLine("Status do Guerreiro: \nDano Espada = {0}\nVida = {1}", seuDano, suaVida);
            Console.WriteLine("--------------------------------------");
            Console.WriteLine("Status do Dragão: \nVida = {0}\n(Dano recebido atual: x{1})", vidaDragao, multiplicadorDanoDragao);
            Console.WriteLine("======================================");
        }

        /// Processa a escolha de ação do jogador.

        private static void AcaoJogador()
        {
            // Sua escolha
            string action = Console.ReadLine();

            // --- AÇÃO DO JOGADOR ---
            switch (action)
            {
                case "1": // [RESPOSTA] O primeiro caso é "1"
                    seuAtaque = seuDano;
                    voceAtacou = true;
                    Console.WriteLine("Você prepara sua ESPADA!");
                    break;
                case "2": // [RESPOSTA] O segundo caso é "2"
                    voceDefendeu = true;
                    Console.WriteLine("Você se prepara para DEFENDER!");
                    break;
                case "3": // Pergaminho
                    // [RESPOSTA] Precisa ter mais de 0 pergaminhos
                    if (contadorPergaminho > 0)
                    {
                        seuAtaque = danoPergaminho;
                        voceAtacou = true;
                        Console.WriteLine("Você usa um PERGAMINHO DE LUZ!");
                        contadorPergaminho--;
                    }
                    else
                    {
                        Console.WriteLine("Sem pergaminhos! Você se DEFENDE por reflexo!");
                        voceDefendeu = true;
                    }
                    break;
                case "4": // Esquivar
                    voceEsquivou = true;
                    Console.WriteLine("Você tenta prever o golpe e ESQUIVAR!");
                    break;
                default: // Meditar
                    voceMeditou = true;
                    Console.WriteLine("Você MEDITA para focar seu poder...");
                    break;
            }
        }


        /// Processa a ação aleatória do dragão.
        private static void AcaoDragao()
        {
            // Escolha do dragão
            int actiondragão = rnd.Next(1, 11); // de 1 a 10

            // --- AÇÃO DO DRAGÃO ---
            switch (actiondragão)
            {
                case 1:
                case 6:
                case 7:
                    ataqueDragao = danoDragao;
                    dragaoAtacou = true;
                    Console.WriteLine("O dragão te ATACA com suas garras!");
                    break;
                case 2:
                case 8:
                    ataqueDragao = 20;
                    dragaoAtacou = true;
                    dragaoCarregouFogo = true;
                    Console.WriteLine("O dragão prepara uma BOLA DE FOGO!");
                    break;
                case 3:
                case 9:
                    vidaDragao += 10;
                    Console.WriteLine("O dragão DESCANSA e recupera 10 de vida.");
                    break;
                case 4:
                case 10:
                    dragaodefendeu = true;
                    Console.WriteLine("O dragão se encolhe para DEFENDER.");
                    break;
                case 5: // Apenas 1 chance em 10 (10%)
                    dragaoFugiu = true;
                    Console.WriteLine("O dragão se assusta e FOGE!");
                    break;
            }
        }

        /// Resolve todo o dano e efeitos especiais do turno.
        private static void ResolucaoDoTurno()
        {
            Console.WriteLine("--- RESOLUÇÃO DO TURNO ---");

            // --- Lógica de Dano (JOGADOR CAUSA DANO) ---

            if (voceAtacou == true)
            {
                int danoRealCausado = seuAtaque * multiplicadorDanoDragao;

                //  A ação é 'dragaodefendeu'
                if (dragaodefendeu == true)
                {
                    danoRealCausado /= 2;
                    Console.WriteLine("O dragão defendeu! Você causou {0} de dano.", danoRealCausado);
                }
                else
                {
                    Console.WriteLine("Você acertou! Você causou {0} de dano.", danoRealCausado);
                }
                vidaDragao -= danoRealCausado;
            }

            // --- Lógica de Dano (DRAGÃO CAUSA DANO) ---
            if (dragaoAtacou)
            {
                if (voceDefendeu == true)
                {
                    ataqueDragao /= 2;
                    Console.WriteLine("Você defendeu! O dragão causou {0} de dano.", ataqueDragao);
                    suaVida -= ataqueDragao;
                }
                else if (voceEsquivou == true)
                {
                    Console.WriteLine("Você esquivou! O ataque do dragão falhou!");

                    if (dragaoCarregouFogo == true)
                    {
                        Console.WriteLine("O dragão errou a bola de fogo e está vulnerável! Ele tomará o dobro de dano!");
                        // se esquivar da bola de fogo, o multiplicador deve ser dobrado
                        multiplicadorDanoDragao *= 2;
                    }
                }
                else
                {
                    // Se você meditou ou atacou, você toma o dano cheio
                    Console.WriteLine("Você foi atingido! O dragão causou {0} de dano.", ataqueDragao);
                    suaVida -= ataqueDragao;
                }
            }

            // --- Lógica das Ações Especiais (Meditar / Penalidades) ---

            // REGRA ESPECIAL: Meditar
            if (voceMeditou == true)
            {
                // [O dano da espada aumenta em 5
                seuDano += 5;
                Console.WriteLine("Sua meditação aumentou o dano da sua espada para {0}.", seuDano);
            }

            //  Penalidade da Esquiva incorreta
            if (voceEsquivou && !dragaoAtacou)
            {
                Console.WriteLine("Você tentou esquivar de um ataque que não veio! Sua espada perde 2 de dano.");
                seuDano -= 2;
                if (seuDano < 0) seuDano = 0; // Não deixa o dano ficar negativo
            }
        }

        /// Mostra a mensagem de fim de jogo baseada no resultado.

        private static void FimDeJogo()
        {
            Console.WriteLine("======================================");
            Console.WriteLine("A BATALHA TERMINOU!");
            if (suaVida <= 0)
            {
                Console.WriteLine("Você foi derrotado pelo dragão... O tesouro continua perdido.");
            }
            else if (dragaoFugiu)
            {
                Console.WriteLine("O dragão fugiu de medo de você! O tesouro é seu!");
            }
            else if (vidaDragao <= 0)
            {
                Console.WriteLine("Você derrotou o dragão! O tesouro é seu!");
            }
            Console.WriteLine("======================================");
        }
    }
    }
