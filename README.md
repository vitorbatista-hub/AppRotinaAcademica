# App de Rotina Acadêmica 📚

**Rotina Acadêmica** é um aplicativo mobile desenvolvido com React Native e Expo como trabalho acadêmico da disciplina **"Tópicos Especiais em Sistemas de Informação"**, do curso de Sistemas de Informação.

O objetivo do projeto é colocar em prática conceitos de desenvolvimento mobile — construção de telas, estilização, navegação e persistência de dados — criando um aplicativo que ajude estudantes a organizar sua rotina acadêmica.

## Funcionalidades

- **Atividades**: cadastrar, editar, excluir e concluir atividades, com prioridade, prazo e descrição. O status (urgente, atrasada, em andamento, concluída) é calculado pela data de entrega.
- **Disciplinas**: cadastrar, editar e excluir disciplinas com professor, horário, sala, cor e ícone; a tela de detalhes reúne as atividades e provas da disciplina.
- **Provas**: cadastrar, editar e excluir provas ligadas às disciplinas.
- **Busca e filtros**: busca por texto em Atividades e Disciplinas, somada ao filtro por status.
- **Notificações de prazo**: tela com os avisos de atividades e provas próximas ou atrasadas, badge no cabeçalho e lembretes locais na véspera (18h) e no dia (8h).
- **Calendário**: seleção de datas pelo seletor nativo do sistema.
- **Dica de estudo**: sugestão na tela de detalhes da atividade, de acordo com o prazo, a prioridade e as provas próximas.
- **Perfil**: nome, curso, semestre e foto (câmera ou galeria), além de estatísticas das atividades.

Todos os dados ficam salvos em um banco SQLite local, criado e preenchido com dados de exemplo na primeira vez que o app abre.

## Telas

| Tela | Rota |
| --- | --- |
| Início | `src/app/(tabs)/index.tsx` |
| Disciplinas | `src/app/(tabs)/discipline.tsx` |
| Atividades / Nova atividade | `src/app/(tabs)/activity/` |
| Provas / Nova prova / Editar prova | `src/app/(tabs)/exam/` |
| Perfil | `src/app/(tabs)/profile.tsx` |
| Detalhes e edição da atividade | `src/app/activity/` |
| Detalhes, cadastro e edição da disciplina | `src/app/discipline/` |
| Editar perfil | `src/app/profile/edit.tsx` |
| Notificações | `src/app/notifications.tsx` |
| Configurações | `src/app/settings.tsx` |

## Tecnologias

- [React Native](https://reactnative.dev/) — desenvolvimento mobile multiplataforma
- [Expo](https://expo.dev/) (SDK 57) — plataforma e ferramentas de desenvolvimento
- [Expo Router](https://docs.expo.dev/router/introduction/) — roteamento baseado em arquivos e navegação
- [Expo SQLite](https://docs.expo.dev/versions/v57.0.0/sdk/sqlite/) — banco de dados local
- [Expo Notifications](https://docs.expo.dev/versions/v57.0.0/sdk/notifications/) — lembretes locais de prazo
- [Expo Image Picker](https://docs.expo.dev/versions/v57.0.0/sdk/imagepicker/) e [Expo File System](https://docs.expo.dev/versions/v57.0.0/sdk/filesystem/) — foto de perfil
- [DateTimePicker](https://github.com/react-native-datetimepicker/datetimepicker) — seletor de datas nativo
- [TypeScript](https://www.typescriptlang.org/) — tipagem estática

## Estrutura do projeto

```
src/
├── app/            # Rotas (Expo Router): abas, detalhes, formulários, notificações e configurações
├── components/     # Componentes reutilizáveis (index.tsx + styles.ts)
├── contexts/       # Estado global: atividades, disciplinas, provas e perfil
├── data/           # Tipos e dados de exemplo
├── database/       # Criação, migrações e dados iniciais do SQLite
├── hooks/          # Foto de perfil e avisos de prazo
├── screens/        # Estilos de cada tela
├── styles/         # Cores, fontes, tamanhos e sombras
└── utils/          # Datas, status, avisos, lembretes, dica de estudo e busca
```

## Como executar

### Pré-requisitos

- [Node.js](https://nodejs.org/) (versão LTS)
- [Expo Go](https://expo.dev/go) no celular, ou um emulador Android / simulador iOS

### Rodando o projeto

1. Instale as dependências

   ```bash
   npm install
   ```

2. Inicie o servidor de desenvolvimento

   ```bash
   npx expo start
   ```

3. Escaneie o QR code com o Expo Go (Android) ou com a câmera (iOS), ou pressione `a` / `i` no terminal para abrir no Android ou iOS.

### Scripts disponíveis

| Comando           | Descrição                                    |
| ----------------- | -------------------------------------------- |
| `npm start`       | Inicia o servidor de desenvolvimento do Expo |
| `npm run android` | Abre o app no Android                        |
| `npm run ios`     | Abre o app no iOS                            |
| `npm run web`     | Abre o app no navegador                      |
| `npm run lint`    | Executa o linter                             |
| `npx tsc --noEmit`| Verifica os tipos                            |

## Autor

Desenvolvido por **Vitor Batista** como parte da disciplina *Tópicos Especiais em Sistemas de Informação*.
