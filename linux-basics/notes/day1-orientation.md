SSH allows for a secure communicatiopn link between machines by relying on cryptographic key pairs rather than exposed credentials.
 In my setup, this enables my virtual machine to authenticate to Github and push code without ever sharing passwords or personal information.
 Github verifies the VM using a public key, which corresponds to a private key that exists only within the virtual machine and ceases to exist if the VM is destroyed.

Using a virtual machine allows me to work and make mistakes in a contained environement without risking my host system. This isolation reduces the potential "blast radius"
of errors. Additionally it enables future projects involving communication between multiuple machines and naturally segues in cloud environments where virutal machines, key-based
authentication, and remote access are standard practice.







