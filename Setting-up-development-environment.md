*************WORK IN PROGRESS***************************

Assumptions: Python 2.7, Postgres, pip, git, pycharm (professional) all installed.  Use Pgadmin III to add a user named "mtgapp" (right click on user roles and add new) that has full permissions. Default password should be "mtg1234". Create db (right click "Databases" select create db) "mtgdb" owner "mtgapp".

Here is how I setup my directory structures (I use powershell for command line):

    C:\projects\cs6920
        mtg --> This is the git repo
        mtgenv --> This is the virtualenv

Here is how to get things going (assuming my directory structure):

    cd c:\projects\cs6920
    git clone https://github.com/jricha22/cs6920 mtg
    virtualenv mtgenv --system-site-packages
    Set-ExecutionPolicy RemoteSigned <-- Required by Powershell to run scripts!
    .\mtgenv\Scripts\activate <-- Be sure to do this step EVERY TIME you start working with a command line!
    cd mtg
    pip install -r requires.txt
    python manage.py migrate <-- You will need to do this everytime you pull if there are model changes!
    python manage.py createsuperuser <-- username "admin" password "admin1234"
    python manage.py runserver 0.0.0.0:8000  <-- starts the server and you should be able to connect to it at localhost:8000 in your browser (including localhost:8000/admin)!


