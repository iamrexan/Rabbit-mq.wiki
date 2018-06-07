`// Sender

`$connection = new AMPWStreamConnection('localhost', port no., 'usernmae', 'password');// create connection`
`$channel = $connection->channel(); // Create channel`

        $channel->queue_declare(
            'name',    #queue name - Queue names may be up to 255 bytes of UTF-8 characters
            false,          #passive - can use this to check whether an exchange exists without modifying the server state
            false,          #durable - make sure that RabbitMQ will never lose our queue if a crash occurs - the queue will survive a broker restart
            false,          #exclusive - used by only one connection and the queue will be deleted when that connection closes
            false           #autodelete - queue is deleted when last consumer unsubscribes
            );

`$msg = new AMPQMessage('some message string'); // Create message`
`$channel->basic_publish('$msg', '', 'queue name'); // publish queue`
`# close your channel`
`# close your connection`

// Reciever

`$connection = new AMPWStreamConnection(Same as sender);// create connection`
`$channel = $connection->channel(); // Create chann`el

        $channel->queue_declare(
            'name',    #queue name - Queue names may be up to 255 bytes of UTF-8 characters
            false,          #passive - can use this to check whether an exchange exists without modifying the server state
            false,          #durable - make sure that RabbitMQ will never lose our queue if a crash occurs - the queue will survive a broker restart
            false,          #exclusive - used by only one connection and the queue will be deleted when that connection closes
            false           #autodelete - queue is deleted when last consumer unsubscribes
            );

`echo "some message to wait" // waiting message`
`$channel->basic_consume('name of the queue', '', false, false, false, $calbackfunction); //basic consume data`

`$callbackfunction = function($msg) { echo 'some message'; } // Create a call back funciton`

// wait for a while untill msg recieved from sender
`while(count($channel->callbacks)) {`
	`$channel->wait();`
`}`
`