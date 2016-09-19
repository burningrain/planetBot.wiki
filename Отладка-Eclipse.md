1. **Конфигурируем запуск jar-файла**
   * Run -> External Tools -> External Tools Configuration
   * В дереве слева кликнуть ПКМ на "Program", нажать "new...". Ввести имя в поле name. Далее:
   * Location = указать путь к java.exe, например: C:\Program Files\Java\jdk1.8.0_101\jre\bin\java.exe
   * Working directory = C:\projects\planetBot\assembly\target
   * Arguments = -Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005 -jar starmarines.jar
   * Нажать "Apply".
2. **Запускаем eclipse на той же jvm**
   * Для этого необходимо добавить в файл eclipse.ini строки (выделены **жирным**):

    <pre>
       --launcher.XXMaxPermSize
        256M
        <b>-vm</b>
        <b>C:/Program Files/Java/jdk1.8.0_101/jre/bin/javaw</b>
        -showsplash
    </pre>
3. **Настраиваем деббагер**
   * Run -> Debug Configuration
   * В дереве слева ПКМ на "Remote java Application" -> "new ..." .Ввести имя в поле name. Далее: 
   * Project = выбираем project
   * Connection type = Standart (Socket attach)
   * Host = localhost
   * Port = 5005
   * Нажать "Apply".
4. **Запускаем External Tools и Debug.**

https://www.ibm.com/developerworks/ru/library/os-eclipse-javadebug/ - статья про jvm и дебаг