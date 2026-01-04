# Create Command
이제 새로운 명령어를 만들어 볼 차례입니다.

새로운 명령어를 만들기 위해서는 `AbstractCommand`를 상속받아 `AbstractCommand#getCommandOptions()` 를 구현해야합니다.

```java
public class Command extends AbstractCommand implements CommandPerformer {
    @Override
    public CommandBuilder getCommandOptions() {
        // Return Command Options
    }

    @Override
    public void perform(CommandSender sender, String[] args) {
        // Some script
    }
}
```

## Command Builder
`CommandBuilder` 는 커맨드를 구성하는 요소를 지정해 주는 객체입니다.

기본적인 형태는 다음과 같습니다
```java
new CommandBuilder("test", Command.class)
    .setDescription("This is TestCommand")
    .addSubCommand(new CommandBuilder("A", SubCommand.class)
            .setTabCompletion(SubCommand.class)
    )
    .addSubCommand(new CommandBuilder("inventory", InventoryCommand.class));
```
하나씩 설명하자면 다음과 같습니다.
- `new CommandBuilder("test", Command.class)`
  - CommandBuilder의 생성자 입니다
    - name: 커맨드의 이름입니다. 예를 들어 `"test"` 로 생성했다면 다음과 같이 사용할 수 있습니다 `./test`
    - performer: 명령어의 실행자입니다. 이 부분이 실질적 명령어 실행을 담당하게 됩니다.
- `CommandBuilder#setDescription("This is TestCommand")`
  - 명령어의 설명입니다.
- `CommandBuilder#addSubCommand(CommandBuilder)`
  - Sub Command 입니다. `./test sub` 와 같은 방식으로 작동되게 할 때 사용됩니다.
- ...etc

와 같이 Builder 형태로 커맨드를 생성할 수 있습니다.

## CommandPerformmer
`CommandPerformer`를 implement 하는 클래스는 모두 `CommandPerformer` 가 될 수 있습니다.
예제 코드에 나와 있는 것 처럼 `CommandPerformer#perform()`를 구현하면 됩니다.

```java
public class Command extends AbstractCommand implements CommandPerformer {
    @Override
    public CommandBuilder getCommandOptions() {
        new CommandBuilder("test", Command.class)
    }

    @Override
    public void perform(CommandSender sender, String[] args) {
        sender.sendMessage("Hello World!");
    }
}
```

## CommandTabCompleter
`CommandTabCompleter` 는 커맨드 자동완성을 담당합니다.
```java
public class SubCommand implements CommandPerformer, CommandTabCompleter {
    @Override
    public void perform(CommandSender sender, String[] args) {
        sender.sendMessage("Test SubCommand");
    }

    @Override
    public List<String> onTabComplete(@NotNull CommandSender sender, @NotNull String[] args) {
        return Bukkit.getOnlinePlayers().stream().map(Player::getName).toList();
    }
}
```
다음과 같이 `CommandTabCompleter` 를 구현하여 자동완성이 작동하는 방식을 지정해 줄 수 있습니다.
위의 예제 코드 같은 경우는 **온라인인 플레이어의 목록**이 자동완성으로 추천되게 됩니다.
- `./test A [Players]`

### AutoTabComplete
`PrismAnchorAPI`는 위 `CommandBuilder`를 읽어 __**자동으로**__ `TabCompleter`를 생성해주는 기능을 가지고 있습니다.

`AutoTabComplete` 는 따로 설정하지 않아도 작동하나. 사용하기 싫은 경우 (SubCommand 목록을 숨기고 싶을때)
- `CommandBuilder#setAutoTabGenerate(boolean)` 을 통해 비활성화 할 수 있습니다.

### Register Command
명령어를 만들었으면 등록을 해줘야겠죠?

등록에는 2가지 방법이 있습니다
- 1\. PrismAnchorAPI 가 자동으로 등록해주는 방식
```java
@AutoRegister(registerType = RegisterType.COMMAND)
public class Command extends AbstractCommand implements CommandPerformer {
...
```
- 2\. `CommandUtils` 로 등록해주는 방식
```java
CommandUtils.register(new Command());
```

PrismAnchorAPI는 `AutoRegister` 를 통해 자동으로 명령어를 등록할 수 있습니다.

자세한 기능은 따로 [Auto Register](https://github.com/Cupelt/PrismAnchor/wiki/Auto-Register_kr) 에서 확인 할 수 있습니다.

## 완성된 예제
```java
@AutoRegister(registerType = RegisterType.COMMAND)
public class Command extends AbstractCommand implements CommandPerformer {
    @Override
    public CommandBuilder getCommandOptions() {
        return new CommandBuilder("test", Command.class)
                .setDescription("This is TestCommand")
                .addSubCommand(new CommandBuilder("A", SubCommand.class)
                        .setTabCompletion(SubCommand.class)
                )
    }

    @Override
    public void perform(CommandSender sender, String[] args) {
        sender.sendMessage("Test Command");
    }
}
```
```java
public class SubCommand implements CommandPerformer, CommandTabCompleter {
    @Override
    public void perform(CommandSender sender, String[] args) {
        sender.sendMessage("Test SubCommand");
    }

    @Override
    public List<String> onTabComplete(@NotNull CommandSender sender, @NotNull String[] args) {
        return Bukkit.getOnlinePlayers().stream().map(Player::getName).toList();
    }
}
```
축하합니다! 당신은 PrismAnchorAPI를 통해 첫 명령어를 만들었습니다!
***
### 이 다음에는 무엇을 해야 하나요?
[← (Implementatation-JavaPlugin) **Previous Page**](https://github.com/Cupelt/PrismAnchor/wiki/Implementatation-JavaPlugin_kr) | [**Next Page** (Auto Register) →](https://github.com/Cupelt/PrismAnchor/wiki/Auto-Register_kr)