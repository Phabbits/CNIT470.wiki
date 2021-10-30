# Server
## Agent manager
`sudo /var/ossec/bin/manage_agents`

## Check whether clients are connected
`sudo /var/ossec/bin/list_agents -c`

## Restart
`/var/ossec/bin/ossec-control restart`

# Agent
## Add server IP to conf
Edit `/var/ossec/etc/ossec.conf`

## Import keys
`sudo /var/ossec/bin/manage_agents`

## Restart
`/var/ossec/bin/ossec-control restart`

## Restart
`/var/ossec/bin/ossec-control restart`