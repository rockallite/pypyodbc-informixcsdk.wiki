Here is my successful attempt to connect to Informix database (v9) via Python on OS X Mountain Lion.

# Install Informix Client SDK

Download Informix Client SDK Developer Edition for Mac OS X x64, 64-bit, 3.70.FC4DE from here:

    http://www14.software.ibm.com/webapp/download/search.jsp?rs=ifxdl

Extract the downloaded .tar file to a folder, and run the following Terminal command inside the folder:

    sudo ./installclientsdk

Do whatever it says to finish the installation.

# Edit sqlhosts file

Copy a sample sqlhosts file to /usr/local/etc:

    cp /Applications/IBM/informix/etc/sqlhosts /usr/local/etc/sqlhosts

Edit the file as needed. Fill out server name, protocol, ip address and service port, separated by tabs.

# Configure environment variables

Open ~/.bash_profile in a text editor, append the following lines:

    export INFORMIXDIR=/Applications/IBM/informix
    export INFORMIXSQLHOSTS=/usr/local/etc/sqlhosts

Remember to restart Terminal to take effects.

# Soft linking dynamic library files

To avoid the annoyance caused by DYLD_LIBRARY_PATH, soft link some dynamic library files to /usr/local/lib：

    ln -s /Applications/IBM/informix/lib/cli/iclit09b.dylib /usr/local/lib/iclit09b.dylib
    ln -s /Applications/IBM/informix/lib/esql/igl4a304.dylib /usr/local/lib/igl4a304.dylib
    ln -s /Applications/IBM/informix/lib/esql/iglxa304.dylib /usr/local/lib/iglxa304.dylib

# Install pypyodbc-informixcsdk

Run the following command from Terminal to install a modified version of [pypyodbc](http://code.google.com/p/pypyodbc/):

    pip install git+https://github.com/rockallite/pypyodbc-informixcsdk.git

# Try it

Open a Python interactive interpreter, type the following command (with database-related parameters replaced by actual values):

    >>> import pypyodbc
    >>> conn = pypyodbc.connect(driver='iclit09b.dylib', server='your_server',
    ...                         db='your_db', uid='username', pwd='password')
    >>> cursor = conn.cursor()
    >>> cursor.execute('CREATE TEMP TABLE ttbl (num DECIMAL(14, 2))')
    >>> cursor.execute('INSERT INTO ttbl VALUES (NULL)')
    >>> cursor.execute('SELECT num FROM ttbl')
    >>> cursor.fetchone()

If the last line prints (None,), then you're done. Otherwise check again from the beginning.