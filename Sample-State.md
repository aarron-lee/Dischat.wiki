```
{
	entities:{
		users: {
			1: { id : 1, // logged in user 
				user_name: 'asdf, 
				email_address: 'example@email.com'
				chatrooms:[...chatroom_ids], 
				messages:[...message_id],
				friends: [...user_ids],
				private_messages_authored:[...private_message_ids],
				private_messages_received:[...private_message_ids] 
			},
			2: { id: 2,
			  	user_name: 'abcd',
			},
		}
		chatrooms:{
			13: { id: 13,
				 title: "App Academy",
				 members:[...user_ids],
				 channels:[...channel_ids]
			 },
			 15: { id: 15,
				 title: "Gamers",
				 members:[...user_ids],
				 channels:[...channel_ids]
			 },
 			 18: { id: 18,
				 title: "chatter",
				 members: [1,2],
				 channels: [1,3]
			 },
		}
		channels:{
			1: { id: 1,
				 name: "news",
				 chatroom_id: 18,
				 messages:[...message_ids]
				 },
			 3: { id: 3,
				 name: "general",
				 chatroom_id: 18,
				 messages:[3,5,10,12]
			 }
		}
		messages:{
			3: { id: 3, 
				author_id: 1, 
				channel_id: 3, 
				created_at: "XX:XX:XX 10/4/2017", 
				body: "there is a new event happening downtown. Let's go as a group?"
			},
			5: { id: 5, 
				author_id: 2, 
				channel_id: 3, 
				created_at: "XX:XX:XX 10/4/2017", 
				body: "Sure, I'd be down"
			},
			10: { id: 10, 
				author_id: 2, 
				channel_id: 3, 
				created_at: "XX:XX:XX 10/4/2017", 
				body: "..Actually, sorry. something just came up"
			}
		}
		private_messages:{
			1: { 
			     id: 1,
			     user_from_id: 1,
			     user_to_id: 2,
			     created_at: "XX:XX:XX 10/1/2017",
			     body: "How's everything going?" }
		}

	}
	errors{
                session: []
        }
	ui{
		modal: false,
		current_channel: 3
	}

	session:{
		current_user:{ id: 5 }
	}


}
```