# fog server doesnt want to update database schema:

> Here is the post with the answer (I prefer vi to nano but I just copied the post as it was from the FOG forums) I will do this and let everyone know:

> Open up﻿
> BASH
> sudo nano /var/www/fog/lib/fog/Config.class.php
> Notate both the host, username & password

> Open up

> BASH
> sudo nano /opt/fog/.fogsettings
> Fill in the following portions

> snmysqluser="{root}"

> snmysqlpass="{password if you have one}"

> ﻿snmysqlhost="{localhost}"

> Reset the mySQL database password to be what is in the config files

> ﻿run﻿
> BASH
> sudo dpkg-reconfigure mysql-server-5.5
> replace the last two numbers if using a different version of mySQL

> ﻿enter in the new password