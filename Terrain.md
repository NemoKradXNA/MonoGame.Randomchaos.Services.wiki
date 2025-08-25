
<img width="550" height="320" alt="image" src="https://github.com/user-attachments/assets/7b3d5d44-e9ae-4bf8-9aef-254c8360b938" />
<img width="550" height="320" alt="image" src="https://github.com/user-attachments/assets/007666ad-153f-4c3e-ab50-7d9806df9e9b" />

I have created a wiki page, just for terrain as there is a lot going on in here and this is probably also a good place for me to put design notes as I am thinking of ways to improve what I already have.

I currently have a working ClipMap/LoD system and I think it is efficient enough to be useful, but terrain is not just about the geometry, it should, I think, also include foliage.

<img width="550" height="320" alt="image" src="https://github.com/user-attachments/assets/f4dc6754-f11d-405f-b4f3-0e76f0a60f5c" />
<img width="550" height="320" alt="image" src="https://github.com/user-attachments/assets/572a8f92-cbbb-466c-96ff-951a00134642" />

Currently my terrain manager sorts and renders all trees and all plants (grass), and this is fine and seems to work well enough, but with large volumes of grass, say a million billboards, the load time takes a while as it generates every billboard. Really I want it to just generate the grass needed for the node you are in.

Also, the billboard system I have is only any good in the DX render pipeline, the GL pipeline does not seem to like instancing. Not sure if this is something I am doing wrong, or the current version of GL supported by MG does not suppurt it.
