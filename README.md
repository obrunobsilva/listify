# Listify

Aplicativo de lista de tarefas em **Flutter** para adicionar, acompanhar e remover tarefas do dia a dia, com os dados salvos no aparelho.

Projeto desenvolvido durante os estudos de Flutter, explorando persistência local de dados, listas dinâmicas e componentes de interação como deslizar para excluir e desfazer ações.

## Funcionalidades

- **Adicionar tarefas** pelo campo de texto, com validação que avisa caso o campo esteja vazio
- **Data e hora de criação** exibidas em cada tarefa, formatadas em português
- **Excluir deslizando** a tarefa para o lado, revelando a ação de deletar
- **Desfazer exclusão** pela opção "Desfazer" no aviso exibido após remover uma tarefa
- **Contador de tarefas pendentes** atualizado conforme a lista muda
- **Limpar tudo** com diálogo de confirmação antes de apagar todas as tarefas
- **Persistência local**: as tarefas ficam salvas no aparelho e são recarregadas ao abrir o app

## Tecnologias

- [Flutter](https://flutter.dev) / Dart
- `shared_preferences` — persistência local das tarefas
- `flutter_slidable` — deslizar para excluir
- `intl` — formatação de datas em português
- `flutter_localizations` — localização do app em português

## Como rodar

Pré-requisito: [Flutter SDK](https://docs.flutter.dev/get-started/install) instalado.

```bash
git clone https://github.com/obrunobsilva/listify.git
cd listify
flutter pub get
flutter run
```

## Autor

Desenvolvido por **Bruno Silva** — Flutter Developer | AI Engineer.

- Instagram: [@obrunobsilva](https://instagram.com/obrunobsilva)
- LinkedIn: [@obrunobsilva](https://www.linkedin.com/in/obrunobsilva)
