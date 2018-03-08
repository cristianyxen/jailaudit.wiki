## jailaudit <generate|mail> mailaddr "jailnames"

Manually generate reports for all running jails:
`jailaudit generate` 

Send reports:
`jailaudit mail mailaddr "jailnames"`

mailaddr can be "-" for stdout
jailnames can be a list of jailnames or "ALL" for showing all available audits

## Example using the crontab

/etc/crontab example:

`0 4 * * * * root /usr/local/bin/jailaudit mail admin@… "foo.example.com bar.example.com"`

Sends report mails of the jails with the hostnames foo.example.com and bar.example.com to the mailaddr. admin@….

