# Différence entre SIGTERM (15) et SIGKILL (9)

Le signal SIGTERM (15) est utilisé pour demander à un processus de s'arrêter normalement. Le processus reçoit le signal et peut terminer les tâches en cours, sauvegarder ses données, fermer les fichiers ouverts et libérer les ressources avant de quitter.

Le signal SIGKILL (9), quant à lui, arrête immédiatement un processus. Le processus ne peut ni intercepter ni ignorer ce signal. Il est donc terminé de façon forcée, sans avoir le temps de sauvegarder son travail ou de fermer correctement les fichiers.

En résumé, SIGTERM permet un arrêt propre et contrôlé, tandis que SIGKILL force l'arrêt immédiat d'un processus lorsque celui-ci ne répond plus.
