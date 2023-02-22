# Creating a webhook

1. Go to [https://ifttt.com/create](https://ifttt.com/create)

## Configuring the "If This"
2. Click "If This" and search for Webhooks.
3. Choose the first option to "Receive a web request with a JSON payload".
4. Choose an Event Name specific to the service you plan to connect to make it easy for you to manage the webhook URL, e.g., Spotify.
5. Click Create Trigger.

## Configuring the "Then That"
6. Now tap "Then That" and search for the service you wish to connect, e.g., Spotify.
7. Choose an action from the service, e.g., Add track to a playlist.
8. Configure the action. For "Add track to a playlist", we have the option to choose a playlist name, e.g., "Songs from AI".
9. Reference the JSON Payload received by the Webhook in your action. For the Spotify scenario here, choose "{{JsonPayload}}" for search query.
10. Tap Create Action.
11. Hit Finish and you are good to go!

## Finishing up
12. To get your webhook URL go to [https://ifttt.com/maker_webhooks/settings](https://ifttt.com/maker_webhooks/settings)
13. Copy the URL value from there. It's of the form https://maker.ifttt.com/use/YOUR_IFTTT_KEY.

# Connecting the IFTTT Webhook to LangChain
In your code when you initialize the agent, instantiate the IFTTTWebhook tool as follows:

```new IFTTTWebhook(`https://maker.ifttt.com/trigger/spotify/json/with/key/${process.env.IFTTTKey}`, 'Spotify', 'Play a song on Spotity.')```
  
Here, spotify in the URL matches the name you chose in step 4 above, and the description matches how you want LangChain to use this tool.

Make sure to save the 

`IFTTTKey=<YOUR_IFTTT_KEY_FROM_STEP_13>`

# What next?
You can use this approach to connect LangChain to your smart-lights, your Roomba, garage door, Twitter, Trello, OneDrive, email, whatever.