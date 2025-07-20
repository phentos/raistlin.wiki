# Crossposting
Spec:
|Component|type|`placeholder`|`max_length`|`required`|
|-:|-|-|-|-|
|title|`Modal`|`"The Sorceress' Summons"`|75|`True`|
|location|`Modal`|`"Barley & Sword, North Park, San Diego"`|||
|hook |`Modal`|`"A group of unlucky schmucks...\n"`|300|`True`|
|description|`Modal`|`"System: 5e\nPlayers: 5..."`||`False`|
|category|`View`|`["event", "game"]`|||
|date |`View`||||
|time |`View`||||



## Inputs
- Use a [Modal](https://discordpy.readthedocs.io/en/stable/interactions/api.html?highlight=modal#discord.ui.Modal) to get textual details
- Use [Views](https://discordpy.readthedocs.io/en/stable/interactions/api.html?highlight=discord%20textstyle#select) to get date/time, roles to ping
- ?How to enable edits?

## Outputs
1. Event, [`scheduled_event`](https://discordpy.readthedocs.io/en/stable/api.html?highlight=event#discord.Guild.create_scheduled_event)  
2. Forum post, [`Threads`?](https://discordpy.readthedocs.io/en/stable/api.html?highlight=event#threads)  
    - [Tag](https://discordpy.readthedocs.io/en/stable/api.html?highlight=event#discord.Thread.add_tags) the post
    - Give the post a formatted name
    - Add an image to the post
    - Should the root message be short and the full in a subsequent?
3. Announcement  
    - Event link, which triggers embed
    - Post link
    - Ping

# Thread activity reporting