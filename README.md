# cron

## My CRON Set-up

I like to use cron to schedule tasks including some housekeeping. It is simple to set-up and easy to use although the actual parameter file can be confusing at first. IBM have a good guide to configuring cron so I won't bother with documenting it here and I've used the exact same instructions multiple times with no problems:

[Steps for customizing the cron daemon | z/OS 3.2.0 | IBM Documentation](https://www.ibm.com/docs/en/zos/3.2.0?topic=daemon-steps-customizing-cron)

I put the cron file in /u/crontab/crontab.file and use the following command to update it when I have made a change:

crontab -u authorised_user /u/crontab/crontab.file

To list entries:

crontab -l

An example of a crontab file could be like this:

> #minute hour day_of_month_1-31 month_of_year_1-12 day_of_week_0-6 cmd

> 30 20 * * 6   submit "//'ZOS.HKEEP.JCL(RACFBACK)'" >/dev/null 2>&1
>
> 30 21 * * 6   submit "//'ZOS.HKEEP.JCL(CATBACK)'" >/dev/null 2>&1
>
> 30 22 * * 6   submit "//'ZOS.HKEEP.JCL(WBACK)'" >/dev/null 2>&1
>
> 30 23 1 * *   submit "//'ZOS.HKEEP.JCL(MBACK)'" >/dev/null 2>&1
>
> 58 23 * * * /u/crontab/purOut.sh > /dev/null
>
> 59 23 * * * submit "//'ZOS.HKEEP.JCL(SMFLOG)'" >/dev/null 2>&1

To work out scheduling, use a website like the following to assist you:

[Crontab.guru - The cron schedule expression generator](https://crontab.guru/)

A small ISPF application has been added here which can assist in maintaining the crontab (I have  auser ZOS which is used for crontab work.)
