# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :**MZOUGHI Mohamed Amine 
**Groupe :**rs1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >La commande kubectl get nodes affiche trois nœuds : un master (k3d-lab-server-0) qui assure la gestion du cluster et deux workers (k3d-lab-agent-0 et k3d-lab-agent-1) qui exécutent les applications. Les trois nœuds sont dans l'état Ready.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >La commande `docker ps` affiche quatre conteneurs : le master, les deux workers et le load balancer. Dans k3d, un nœud Kubernetes est concrètement un conteneur Docker dans lequel s'exécute k3s. Cela permet de simuler un cluster Kubernetes sans utiliser plusieurs machines physiques ou virtuelles.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >La commande `kubectl create deployment` a créé trois objets Kubernetes : un Deployment nommé `web`, un ReplicaSet chargé de maintenir le nombre de réplicas souhaité et un Pod contenant le conteneur Nginx. Ensuite, la commande `kubectl expose` a créé un Service de type ClusterIP permettant d'accéder à l'application.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Après avoir supprimé le pod `web-68d995574f-szlnc`, Kubernetes a automatiquement créé un nouveau pod nommé `web-68d995574f-j8xjp`, qui est passé à l'état Running en deux secondes. Cela s'explique par le fait que le ReplicaSet maintient le nombre de réplicas défini dans le Deployment. Ce mécanisme d'auto-réparation permet de rétablir automatiquement l'application.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non, le message personnalisé a disparu après la suppression du pod. La modification avait été effectuée directement dans le système de fichiers du conteneur. Kubernetes a recréé un nouveau pod à partir de l'image Nginx d'origine, sans conserver les modifications apportées à l'ancien conteneur.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le port-forward était associé à un pod précis. Lorsque ce pod a été supprimé, la connexion a été interrompue, comme le confirme le message « error: lost connection to pod ». Il a donc fallu relancer le port-forward pour accéder au nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >La commande kubectl create utilise une approche impérative, dans laquelle on indique directement à Kubernetes la ressource à créer. La commande kubectl apply utilise une approche déclarative : on décrit l'état souhaité dans des fichiers YAML et Kubernetes crée ou met à jour les ressources pour atteindre cet état. Cette approche permet également de versionner la configuration avec Git.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector permet au Service d'identifier les pods vers lesquels il doit rediriger le trafic grâce à leurs labels. Dans notre cas, le selector app: site correspond aux pods de notre Deployment site. Si aucun pod ne correspond au selector, le Service ne dispose d'aucune cible et l'application devient inaccessible via ce Service.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
NAME                   READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
site-75775484b-k4qsp   1/1     Running   0          14s     10.42.2.6   k3d-lab-agent-1    <none>           <none>
site-75775484b-s9r6d   1/1     Running   0          14s     10.42.1.7   k3d-lab-server-0   <none>           <none>
site-75775484b-vkdzm   1/1     Running   0          3m48s   10.42.0.6   k3d-lab-agent-0    <none>           <none>
   ```
   Les trois réplicas sont répartis sur les trois nœuds du cluster, soit un pod sur le master et un pod sur chaque worker.
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le nouveau pod est passé à l'état ErrImagePull, puis ImagePullBackOff, car Kubernetes ne parvenait pas à télécharger l'image nginx:9.99, qui n'existe pas. La commande kubectl describe pod -l app=site m'a permis d'identifier le problème.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui, le site restait accessible pendant la panne. Grâce à la stratégie RollingUpdate, les trois anciens pods utilisant l'image nginx:1.28 sont restés opérationnels. Le Service a donc continué à rediriger le trafic vers les pods fonctionnels malgré l'échec du nouveau pod.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://ideal-happiness-xj5xp77pjp5fvp5q-8585.app.github.dev
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >La commande kubectl get deploy mario -o yaml permet de retrouver le Deployment créé depuis Portainer. Portainer et kubectl communiquent avec le même composant du cluster : le serveur API Kubernetes (kube-apiserver). Portainer permet donc de gérer graphiquement les mêmes ressources que kubectl en ligne de commande.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    - **Bonus A — Ingress :** J'ai configuré un Ingress permettant d'accéder au site depuis le port 8081 sans utiliser de port-forward. Après la suppression d'un pod, le site est resté accessible grâce aux autres réplicas.

- **Bonus B — Probes et ressources :** J'ai ajouté une readinessProbe HTTP ainsi que des limites et des demandes de ressources CPU et mémoire. En utilisant volontairement le chemin `/nope`, le nouveau pod est passé à l'état Running mais n'était pas Ready (0/1). Les anciens pods sont restés opérationnels. J'ai ensuite rétabli la configuration correcte.

- **Bonus C — Maintenance d'un nœud :** J'ai effectué un drain du nœud `k3d-lab-agent-0`. Kubernetes a recréé le pod du site sur un autre nœud afin de maintenir les trois réplicas disponibles. J'ai ensuite réactivé le nœud avec la commande `kubectl uncordon`.

- **Bonus D — Namespaces :** J'ai créé le namespace `prod` et déployé une deuxième instance du site à partir des mêmes manifestes YAML. Les trois réplicas sont opérationnels et les ressources sont séparées de celles du namespace `default`.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
