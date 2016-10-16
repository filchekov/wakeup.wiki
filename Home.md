# wake up for windows. autor: filchekov vyacheslav. e-mail: filchekov@mail.ru freeware product.

## COMMAND SYNTAX:
       wakeup [-f] [--help] {<-s secons_count> | <-d datetime_format>}

## OPTIONS:
    -f     sleep immediately after launch
    --help this help
    -s     wake up after a specified number of seconds
    -d     wake up at a specified time and date in the format dd:mm:yyyy:hh:mm:ss
               where:
                  dd - day
                  mm - month
                  yyyy - year
                  hh - hour
                  mm - minute
                  ss - second
## EXAMPLE:
        wakeup -f -s 60
            sleep and then wake up in a minute.

        wakeup -f -d 16:10:2016:15:08:02
            sleep and then wake up to the 10/16/2016 15:08:02.
