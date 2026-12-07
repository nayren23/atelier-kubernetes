# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**CHOUCHANE / Rayan :**
**Groupe : 1**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >Le cluster comporte 3 nœuds :
   - server-0 : le nœud Control Plane, qui gère le cluster et prend les décisions d'orchestration.
   - agent-0 et agent-1 : les deux Workers, qui exécutent les applications et leurs Pods.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >La commande docker ps affiche les conteneurs Docker en cours d'exécution. On retrouve notamment les conteneurs correspondant aux trois nœuds Kubernetes, ainsi que le Load Balancer.
   Avec k3d, un nœud Kubernetes est concrètement un conteneur Docker qui exécute k3s. Il ne s'agit donc pas d'une machine physique ou d'une machine virtuelle distincte.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >La commande crée un Deployment. Celui-ci crée ensuite un ReplicaSet, qui est chargé de maintenir le nombre de Pods souhaité. Dans notre cas, un Pod nginx est créé.
   La commande kubectl expose deployment web --port=80 crée ensuite un Service pour rendre l'application accessible dans le cluster.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Kubernetes a automatiquement créé un nouveau Pod pour remplacer celui qui venait d'être supprimé.
   Le ReplicaSet associé au Deployment surveille le nombre de Pods disponibles et cherche à maintenir l'état désiré. Le nouveau Pod possède un nom différent, mais il reprend la configuration du Deployment.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non, le message n'a pas survécu. La modification avait été effectuée directement dans le système de fichiers du conteneur nginx.
   Ce système de fichiers est éphémère : lorsque le Pod est supprimé, Kubernetes en crée un nouveau à partir de l'image nginx d'origine. Les modifications réalisées manuellement dans l'ancien conteneur sont donc perdues.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le port-forward était connecté à un Pod précis derrière le Service. Lorsque ce Pod a été supprimé, la connexion a été interrompue.
   Il est donc nécessaire de relancer le port-forward pour qu'il se connecte à un Pod disponible.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > - kubectl create permet de créer des ressources directement à partir de commandes exécutées dans le terminal. C'est une approche impérative : on indique à Kubernetes les actions à effectuer.
   - kubectl apply utilise une approche déclarative : on décrit l'état souhaité dans des fichiers YAML. Kubernetes applique cette configuration et peut également mettre à jour les ressources existantes pour les faire correspondre à cet état.
   - Cette approche facilite la gestion, la reproductibilité et le versionnement des configurations avec Git.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector permet au Service d'identifier les Pods auxquels il doit transmettre le trafic, grâce à leurs labels.
   Si aucun Pod ne correspond aux labels indiqués, le Service ne possède aucun endpoint. Il ne peut donc transmettre aucune requête à l'application.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS             RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
   site-5cc664db9c-l9hc5   1/1     Running            0          2m26s   10.42.0.6   k3d-lab-server-0   <none>           <none>
   site-5cc664db9c-m658b   1/1     Running            0          2m39s   10.42.1.7   k3d-lab-agent-0    <none>           <none>
   site-5cc664db9c-nxrpf   1/1     Running            0          2m34s   10.42.2.9   k3d-lab-agent-1    <none>           <none>
   site-fc576997-njr85     0/1     ImagePullBackOff   0          106s    10.42.1.8   k3d-lab-agent-0    <none>           <none>
   ```
   Les trois réplicas opérationnels sont répartis sur les trois nœuds du cluster. On remarque également un quatrième Pod en ImagePullBackOff, correspondant à la tentative de mise à jour avec une image incorrecte. Les trois anciens Pods continuent de fonctionner.
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le Pod passe par les statuts ErrImagePull, puis ImagePullBackOff.
   L'image ou le tag demandé n'étant pas disponible dans le registre, Kubernetes ne parvient pas à la télécharger.
   La commande `kubectl describe pod <nom-du-pod>` permet d'identifier la cause exacte dans la section Events.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui, le site restait accessible grâce aux autres réplicas qui fonctionnaient toujours.
   Kubernetes utilise une stratégie de Rolling Update qui permet de remplacer progressivement les anciens Pods. Le nouveau Pod étant en erreur, les anciens Pods disponibles continuent de recevoir le trafic via le Service.
   Cela permet de maintenir l'application disponible malgré l'échec de la mise à jour.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://vigilant-eureka-rvvw5wqq97wf5g6q-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >Oui, Portainer et kubectl communiquent tous les deux avec le Kubernetes API Server.
   La différence est principalement l'interface utilisée : kubectl permet de piloter le cluster en ligne de commande, tandis que Portainer propose une interface graphique.
   Les deux outils permettent de gérer les mêmes ressources Kubernetes, notamment les Deployments, Services et Pods.

## Bonus (facultatif)

14. Bonus réalisés et remarques :

   > **Bonus A — Ingress :** Mise en place d'un Ingress avec Traefik pour exposer le site via le port 8081. Le site reste accessible sans utiliser de `port-forward` directement vers un Pod.
   >
   > **Bonus B — Probes et ressources :** Ajout d'une `readinessProbe` HTTP pour vérifier que nginx est prêt à recevoir du trafic. Configuration également des ressources CPU et mémoire avec des `requests` et des `limits`. Une probe pointant vers un chemin inexistant empêche le Pod d'être considéré comme prêt.
   >
   > **Bonus C — Maintenance d'un nœud :** Utilisation de `kubectl drain` pour évacuer les Pods d'un Worker avant maintenance, puis de `kubectl uncordon` pour le rendre de nouveau disponible. Les Pods recréés ne reviennent pas automatiquement sur leur ancien nœud.
   >
   > **Bonus D — Namespaces :** Création d'un namespace `prod` et déploiement d'une deuxième instance du site. Les ressources des namespaces `default` et `prod` sont séparées logiquement et peuvent avoir les mêmes noms.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
