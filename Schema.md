
# Database Schema

## users
```
  id              :integer          not null, primary key
  email_address   :string           not null, unique, indexed
  username        :string           not null, unique, indexed
  password_digest :string           not null
  session_token   :string           not null, unique
  image_url       :string           not null
  created_at      :datetime         not null
  updated_at      :datetime         not null
```

## chatrooms
```
  id          :integer          not null, primary key
  title       :string           not null
  image_url   :string           not null
  owner_id    :integer          not null, foreign key, indexed
  created_at  :datetime         not null
  updated_at  :datetime         not null
```
* ```owner_id``` references ```users```

## channels
```
  id          :integer          not null, primary key
  name        :string           not null
  chatroom_id :integer          not null, foreign key, indexed
  description :text             not null
  created_at  :datetime         not null
  updated_at  :datetime         not null
```
* ```chatroom_id``` references ```chatrooms```
## members
```
  id          :integer          not null, primary key
  chatroom_id :integer          not null, foreign key, indexed
  user_id     :integer          not null, foreign key, indexed
  created_at  :datetime         not null
  updated_at  :datetime         not null
```
* ```user_id``` references ```users```
* ```chatroom_id``` references ```chatrooms```
## messages
```
  id         :integer          not null, primary key
  body       :text             not null
  owner_id   :integer          not null, foreign key, indexed
  channel_id :integer          not null, foreign key, indexed
  created_at :datetime         not null
  updated_at :datetime         not null
```
* ```owner_id``` references ```users```
* ```channel_id``` references ```channels```
## friends
```
  id               :integer          not null, primary key
  user_id          :integer          not null, foreign key, indexed
  friend_id        :integer          not null, foreign key, indexed
  pending_status   :boolean          not null
  created_at       :datetime         not null
  updated_at       :datetime         not null
```
* ```user_id``` and ```friend_id``` both reference ```users```
## private_messages
```
  id         :integer          not null, primary key
  user_from  :integer          not null, foreign key, indexed
  user_to    :integer          not null, foreign key, indexed
  body       :text             not null
  created_at :datetime         not null
  updated_at :datetime         not null
```
* ```user_from``` and ```user_to``` both reference ```users```

## sticker_packs
```
  id         :integer          not null, primary key
  name       :string           not null
  created_at :datetime         not null
  updated_at :datetime         not null
```
## stickers
```
  id               :integer          not null, primary key
  sticker_pack_id  :integer          not null, foreign key, indexed
  image_url        :text             not null
  name             :string           not null
  created_at       :datetime         not null
  updated_at       :datetime         not null
```
* ```user_from``` and ```user_to``` both reference ```users```