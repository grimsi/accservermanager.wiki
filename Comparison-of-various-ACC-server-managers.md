You should know that my application is currently not the only ACC server manager thats publicy available and each application comes with its own pros and cons.
Here I want to show you a short comparison of every ACC server manager that I know of while being as neutral as possible to help you choose which application you want to install.

|  | [grimsis ACC Server Manager](https://github.com/grimsi/accservermanager) | [gotzls ACC server manager](https://github.com/gotzl/accservermanager) |
| ------- |:--------------------------:|:-------------------------:|
| Technology | Angular, Java Spring, MongoDB | Python Django, SQLite |
| Installation | Docker: very easy<br>Linux: easy<br>Windows: hard | Docker: very easy<br>Linux: easy<br>Windows: hard |
| Performance | Good (each server runs in its own container) | Very good |
| Security | Very good | Good (each server runs in the host container) |
| Configuration | Very flexible, but complex | Less flexible, but easier |
| Flexibility | Very good (seperate frontend and backend) | Good (frontend and backend in one application) |
| Documentation | Good | OK |
| Scalability | Very good (multiple containers) | Limited (just one container) |
| Multiple instances | Yes | Yes |
| Multiple events | Yes | Yes |
| Multiple Users | No (planned) | Yes |
| Realtime UI | Yes | Partial |
| Multiple Server versions | Yes | No |
| Log Output in UI | No (currently in progress) | Yes |
| Result Output in UI | No (planned) | No (planned) |
| Actively maintained | Yes (ACC 0.7) | Yes (ACC 0.6) |

Conclusion: Both applications offer you the necessary core functionality to host and manage multiple ACC servers at once.
Both of them offer unique features and have differences in performance, security and configurability.
For now its probably easier to use gotzls ACC server manager since its easier to install and allows the user to read logs and results of the servers. However if you need a scalable and secure application, then my manager may be better suited for the job. In the end its your decision which one to use, so be sure to take a look at both of them.