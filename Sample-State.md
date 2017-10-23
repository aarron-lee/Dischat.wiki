```
normalized state:



{
	entities:{
		users: {
			{ id, 
			user_name, 
			chatrooms:[...chatroom_ids], 
			messages:[...message_id],
			private_messages_authored:[...private_message_ids],
			private_messages_received:[...private_message_ids] 
			}
		}
		chatrooms:{
			{ id,
			 title,
			 owner_id,
			 members:[...user_ids],
			 channels:[...channel_ids]
			 }
		}
		channels:{
			{ id,
			 name,
			 chatroom_id,
			 messages:[...message_ids] }
		}
		messages:{
			{ id, author_id, channel_id, timestamps, body }
		}
		private_messages:{
			{ id, user_from_id, user_to_id, timestamps, body }
		}

	}
	
	ui{
		
	}

	session:{
		current_user:{ { user_id } }
	}


}

```