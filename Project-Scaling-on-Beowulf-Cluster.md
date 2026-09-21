## Option one: splitting one model across the compute nodes

Beowulf cluster -> One large model gets cut into chunks, layer by layer, and each compute node holds a slice of it. So node one might hold the first forty layers, node two the next forty, and so on. A request has to physically pass through every node in sequence to generate each word.

The problem is LM Studio doesn't support this on its own, it only runs on the machine it's on. You'd need a separate tool built specifically for this, something like Distributed Llama, which connects nodes over Ethernet and splits the model's memory across them. And because every single word generated has to travel across the network between nodes, the network itself becomes the bottleneck. It also means way more setup, more to debug, and more that can go wrong.

So doing this would be great if the model is too big to fit on one compute node's RAM or VRAM in the first place. For us, that's not the case.

## Option two: separate copies, load balanced


Instead of splitting one model, each compute node just runs its own full, independent copy of LM Studio, with a model that fits comfortably on that node by itself. Then the head node acts as a load balancer, sending each incoming chat request to whichever node is free.

### The benefits: 
* If one node goes down or reboots, the others keep answering requests, so it's more reliable. 
* The app code barely changes either, since every LM Studio instance speaks the same API no matter which physical node it's running on. 
* And it scales in a really straightforward way, more available nodes just means more requests handled at once.

## Why load balancing will be a good pick

- Basically, splitting one model only solves a problem we don't have, capacity. 
- What we actually need is throughput(how many requests the model can handle in a given amount of time) and reliability, more users served at once without the app falling over. 
- The load balanced approach solves exactly that, with a fraction of the complexity, and it's much easier to demonstrate and explain in a report or a demo.