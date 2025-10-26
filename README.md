# コマンドライン引数について

半角スペース区切りで引数使用する

javac Main.java

java Main.java HelloWrold java Main.java Hello, Wrold

Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 1 out of bounds for length 1
        at Main.main(Main.java:4)

java Main.java Hello, Wrold

java Main.java Hello World
