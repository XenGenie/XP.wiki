```mermaid
flowchart TD
	start(Click Talk) --> modal1(Open New Post Modal)
	modal1 --> text{What do you want to say?}
	text -- Cancel --> close(Close Prompt)
	text -- Say it --> post(Make Post)

```