Welcome to the PluginLib wiki!

# Create a NPC
```java
NPC npc = new NPC(location, npcUUID, displayname, skinName);
npc.register(); //register the NPC to use it in events
npc.enableAutoSpawn(); //spawn the NPC automaticly to a player that joins
```

### Handle NPC interaction
```java
@EventHandler
public void onInteract(PlayerInteractAtNPCEvent e) {
	NPC npc = e.getNPC(); //get the npc from the event
	Player player = e.getPlayer(); //get the player who clicked at the npc
	NPCAction action = e.getAction(); //get the action that the player performed. eg. ATTACK, INTERACT, INTERACT_AT
}
```
# Packets
## Get incomming packets from Client
```java
@EventHandler
public void onPacketReceived(ChannelReadEvent e) {
	Player player = e.getPlayer(); //get the player who sended the packet
	Packet<?> packet = (Packet<?>) e.getPacket(); //get the packet
	ChannelHandlerContext context = e.getChannelHandlerContext(); //get the channelhandler
}
```
	
## Get packets which the server sends
	
```java
@EventHandler
public void onPacketSend(PacketSendEvent e) {
	Player player = e.getTo(); //get the player who should receive the packet
	Packet<?> packet = (Packet<?>) e.getPacket(); //get the packet
	ChannelHandlerContext context = e.getChannelHandlerContext(); //get the channelhandler
	ChannelPromise promise = e.getChannelPromise(); //get the channel promise
}
```
	
# Getting user Input
## Get string input
	
```java
public void tutorial(Player p) {
	String question = "How you want call your pet?";
	InputHandler.getInputFrom(p, question, new MessageHandler() {
			
		@Override
		public void onMessageDenied(String message) {
			p.sendMessage("§cYou are not allowed to call your pet " +message);
				
		}
			
		@Override
		public void onHandlerRemoved() { //only when handleMessage returns true.
			//example: get another input etc. ...
				
		}
			
		@Override
		public boolean handleMessage(String message) {
                       //dont get another input here
			boolean accept = !message.equals("Admin");
			if(accept) p.sendMessage("§7Your petsname is now " + message); 
			return accept;
		}
	});
}
```
	
### Why not get another input on **handleMessage()**?
After `handleMessage()` returns `true`, the `Messagehandler` gets removed from the listener. When you set another input there, the new `Messagehandler` gets removed immediately after the return statement.
## Get boolean input
	
```java
public void tutorial(Player p) {
	String question = "Do you want call your pet cutie?";
	InputHandler.getYesNoFeedback(p, question, "§a[Yes]", "§c[No]", new YesNoCallback() {
			
		@Override
		public void onHandlerRemoved(boolean state) {
			//state is false when decline, and true when accept
			//get another input here, if you want
		}
			
		@Override
		public void decline() {
			p.sendMessage("Your pets name is now not cutie!");	
		}
			
		@Override
		public void accept() {
			p.sendMessage("You called your pet cutie!");	
		}
	});
}
```
	
# Bungeecord
## Send user to another server
`BungeeAPI.sendToServer("Lobby-1", player);` send the player to the server Lobby-1
# ItemBuilders
## The ItemBuilder
Create a diamondblock with the name **Diamooonddds** :D and the lore **Iam rich!!**

```java
ItemStack stack = new ItemBuilder(Material.DIAMOND_BLOCK).setName("Diamooonddds :D").setLore("Iam rich!!").build();
```
## The SkullBuilder
Create the Skull of Notch with the name **I created Minecraft!** and the lore **now iam rich!**

```java
ItemStack stack = new SkullBuilder("Notch").setName("I created Minecraft!").setLore("now iam rich!").build();
```
## The ArmorBuilder
Create a red leather chestplate with the name **Red Chestplate** and the lore **That's nice!**

```java
ItemStack stack = new ArmorBuilder(Material.LEATHER_CHESTPLATE).setColor(Color.RED).setName("Red Chestplate").setLore("That's nice!").build();
```

# Object writing and reading
## Writing objects

```java
public void writeNicePlayers() {
	List<String> nicePlayers = new ArrayList<>();
	nicePlayers.add("Me");
	ObjectHelper writer = new ObjectHelper(new File("Your Path")).writer();
	writer.writeObject(nicePlayers);
	writer.closeWriter();
}
```
	
	
## Reading objects

```java
public void readNicePlayers() {
	ObjectHelper reader = new ObjectHelper(new File("Your Path")).reader();
	List<String> nicePlayers = (List<String>) reader.readObject();
	reader.closeReader();
}
```

	
### Please note!
The file have to be existent, otherwise it will cause errors.