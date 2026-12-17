# Who picks my Java? 🧐

I installed OpenJDK 25 on Fedora to practise DSA. Then I found **eight entries** in `/usr/lib/jvm`.

Did I somehow install Java eight times? 🤡

## 1. Who governs the symlink?

When I type `java`, Bash searches the directories in `PATH` for an executable. On my machine, that search led to `/usr/bin/java`.

A little investigation with `namei /usr/bin/java` revealed the whole journey.

```text
/usr/bin/java
    ↓
/etc/alternatives/java
    ↓
/usr/lib/jvm/java-25-openjdk/bin/java
```

Now suppose I install Java 21 tomorrow. Who decides whether that middle symlink changes its destination?

Enter **`alternatives`**. It manages the system's choice between registered programs that can do the same job.

## 2. How does `alternatives` decide?

When Fedora installs an OpenJDK package, the package registers its Java launcher with `alternatives` and assigns it a numerical priority.

- **Automatic mode** picks the registered candidate with the highest priority.
- **Manual mode** keeps the user's selection while that candidate remains available.

The order in which I install the JDKs doesn't decide the winner. Fedora generally gives newer OpenJDK versions higher priorities, with [some exceptions](https://fedoraproject.org/wiki/Changes/Java25AndNoMoreSystemJdk).

I can check the mode, candidates and priorities with

```bash
alternatives --display java
```

Here's the interesting bit from my machine.

```text
java - status is auto.
 link currently points to /usr/lib/jvm/java-25-openjdk/bin/java
/usr/lib/jvm/java-25-openjdk/bin/java - priority 25000522
```

So if I install Java 21 with a lower priority, Java 25 keeps its spot. Simply extracting a JDK archive somewhere doesn't register it with `alternatives` either.

## 3. Where the hell is `javac`?

I looked through the followers listed under `java`. No `javac` anywhere.

Turns out `alternatives` manages **groups of links**. Each group has a leader. When its selection changes, the followers switch along with it.

I found two groups worth looking at.

```bash
alternatives --display java
alternatives --display javac
```

```text
java (leader)              javac (leader)
├── alt-java               ├── jar
├── keytool                ├── javadoc
├── rmiregistry            ├── jshell
└── jre                    ├── javap
                           ├── java_sdk
                           └── ...many more
```

Both groups were in automatic mode and selected OpenJDK 25. But they make their choices independently. I could end up compiling with one Java version and running with another.

Keep an eye on those two followers, `jre` and `java_sdk`. We're about to meet them again.

## 4. The mysterious residents of `/usr/lib/jvm`

```bash
tree -L 1 /usr/lib/jvm
```

```text
/usr/lib/jvm
├── java -> /etc/alternatives/java_sdk
├── java-25 -> /etc/alternatives/java_sdk_25
├── java-25-openjdk
├── java-openjdk -> /etc/alternatives/java_sdk_openjdk
├── jre -> /etc/alternatives/jre
├── jre-25 -> /etc/alternatives/jre_25
├── jre-25-openjdk -> /etc/alternatives/jre_25_openjdk
└── jre-openjdk -> /etc/alternatives/jre_openjdk
```

Seven impostors. One actual directory. 🤡

The names let a program be as specific as it needs to be.

| Entry | What it asks for |
|---|---|
| `java` | The selected JDK |
| `java-25` | The selected JDK for Java 25 |
| `java-openjdk` | The selected OpenJDK |
| `java-25-openjdk` | This particular OpenJDK 25 installation |
| `jre` | The selected Java runtime |

The remaining `jre` entries follow the same naming pattern for runtimes.

## 5. Same name, different destinations

There's a sneaky difference between `/usr/bin/java` and `/usr/lib/jvm/java`. One gets me an **executable**. The other gets me a **directory**.

I traced the two directory links with

```bash
namei /usr/lib/jvm/java
namei /usr/lib/jvm/jre
```

```text
/usr/lib/jvm/java                    /usr/lib/jvm/jre
    ↓                                    ↓
/etc/alternatives/java_sdk           /etc/alternatives/jre
    ↓                                    ↓
/usr/lib/jvm/java-25-openjdk         /usr/lib/jvm/java-25-openjdk
```

Both paths ended at the same directory on my machine. But remember who controls each link?

- `/usr/lib/jvm/java` follows **`javac`** through `java_sdk`.
- `/usr/lib/jvm/jre` follows **`java`** through `jre`.

In the output of `namei`, look for `l` for a symbolic link, `d` for a directory and `-` for a regular file.

## 6. Wait, how can a symlink have contents?

These two commands gave me the exact same listing.

```bash
tree -L 1 /usr/lib/jvm/java
tree -L 1 /usr/lib/jvm/java-25-openjdk
```

Linux follows a symbolic link even when it appears **in the middle of a path**. Once it reaches the target directory, it continues working through the rest of the path.

```text
/usr/lib/jvm/java/bin/jshell
             ↓
/usr/lib/jvm/java-25-openjdk/bin/jshell
```

I'm looking inside the same directory through two different paths. Nothing got duplicated.

### One launcher, three ways to reach it

With both groups pointing to OpenJDK 25, these three paths should lead to the same Java launcher. Here's how to check.

```bash
ls -Li /usr/bin/java \
       /usr/lib/jvm/java/bin/java \
       /usr/lib/jvm/java-25-openjdk/bin/java
```

- `-L` follows symbolic links.
- `-i` prints the inode number.

On the same filesystem, matching inode numbers mean the paths refer to the same file.

## 7. What does this mean for `JAVA_HOME`?

If I want to stick to OpenJDK 25, I can use

```bash
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk
```

If I want to follow Fedora's selected JDK, I can use

```bash
export JAVA_HOME=/usr/lib/jvm/java
```

Both lead to the same installation today. Tomorrow, if the `javac` group switches to Java 21, the first path still points to OpenJDK 25 while the second follows the switch.

Here's the neat bit. **The string stored in `JAVA_HOME` can stay exactly the same while the directory it leads to changes.**

## 8. Connecting the dots

| Mechanism | What it does |
|---|---|
| `PATH` | Tells Bash where to search for executable commands, in order |
| `JAVA_HOME` | Tells tools that honour it which Java installation to use |
| `alternatives` | Selects which registered installation a group of links points to |
| Symbolic links | Let one pathname lead to another file or directory |

One last detail ties it all together. If I put a particular JDK's `bin` directory first in `PATH`, Bash can find `java` there before it ever reaches `/usr/bin/java`. In that case, the system's choice in `alternatives` doesn't decide which launcher I run.

The underlying idea is **indirection**. We can change where a path leads without changing every program that uses it.

All this to remove an element from an array. 🙏
