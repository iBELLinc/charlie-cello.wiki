### Event Triggers

Charlie is ready to celebrate a plethora of important and silly dates. He does this through the date/time python library. On a given day he will run the following code:

`if (date.month == x):
        with open(DEFAULT, 'rb') as image:
            await main.client.user.edit(avatar = image.read())`

This code will check if the specific month (or day) is reached and then it will update Charlie's avatar to conform with that holiday. This requires custom images for each desired holiday to be added to the _assets/avatar_ folder. Each holiday is included in a series of if/else statements within avatar_update.py.

