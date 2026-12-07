# Hi, I'm Felipe 👋

**Software Engineer · C++ & Safety-Critical Systems**

I write C and modern C++ for systems where failure is not an option. Right now I'm at **SEA:ME** in Porto, building the software of a ROS 2 robot arm: the safety layer, the hardware driver, and CI and testing on the real arm. Before that, the Common Core at **42 Porto**.

---

## 🚀 Featured Projects

### 🦾 [Positronic: ROS 2 Robot Arm](https://github.com/SEAME-pt/Team3_Positronic) · SEA:ME, team of 6
Control software for a robot arm, built with safety-critical practices: ADRs, verification on the real hardware, and a safety-impact note in every PR review.
- **My part:** the safety supervisor (one halt path for every fault) and the dead-man check in the driver; the link watchdog, fault latching and safe power-on in the C++ serial driver; the Docker dev container and CI (PR checks ~14 → ~4 min, clang-tidy as a gate).
- **Stack:** C++17, ROS 2, CMake, GoogleTest, GitHub Actions, Docker

### 🌐 [HTTP/1.1 Web Server](https://github.com/feazeved/webserv) · team of 3
A C++ HTTP/1.1 server on a single non-blocking epoll loop, with an nginx-style config and CGI in Python, PHP and Rust.
- **My part:** the event loop, config parsing with unit tests (Catch), and the multiplayer browser demo built on top.

### 🐚 [100% Malloc-free Minishell](https://github.com/zendeim/minishell) · team of 2
A Bash-like shell with zero dynamic allocation, following NASA's Power of Ten so memory use stays bounded and predictable.
- **My part:** the raw-mode (termios) line editor, the tokenizer and syntax validation. Behaviour checked against Bash case by case.

### 🍝 [Dining Philosophers](https://github.com/feazeved/Philosophers)
Up to 512 philosophers as threads (mutexes) or processes (semaphores), checked with ThreadSanitizer and Helgrind.

---

## 🛠 Engineering Stack

**Languages:** ![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![C++17](https://img.shields.io/badge/C++17-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python_(tooling)-3776AB?style=flat&logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/Shell_Script-121011?style=flat&logo=gnu-bash&logoColor=white)

**Systems & Tools:** ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat&logo=ros&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GoogleTest](https://img.shields.io/badge/GoogleTest-4285F4?style=flat&logo=google&logoColor=white)
![clang-tidy](https://img.shields.io/badge/clang--tidy-262D3A?style=flat&logo=llvm&logoColor=white)
![GDB](https://img.shields.io/badge/GDB-00599C?style=flat)
![Valgrind](https://img.shields.io/badge/Valgrind-808080?style=flat)

---

## 🧠 How I Work

- **Safety first:** NASA Power of Ten, the V-model, one path to the safe state.
- **Test first:** a failing test before the fix, then evidence on the real hardware.
- **Predictability:** stack and static allocation over the heap where it matters.

---

## 📫 Let's connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fesuassuna/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:felpssuassuna@gmail.com)
