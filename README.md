# GED_FinalPractical

Scene - 
<img width="969" height="439" alt="image" src="https://github.com/user-attachments/assets/7f0d3a82-320f-4140-9f55-758656fe0107" />
<img width="1280" height="776" alt="image" src="https://github.com/user-attachments/assets/492a5844-4367-4fec-b7e2-3fd7026f09da" />
<img width="965" height="324" alt="image" src="https://github.com/user-attachments/assets/3984dd26-1c08-43b2-8d14-0ec81938fa0c" />



Since i am using unreal engine I had to do this in third person 3d what i have made is i took a long section and covered it with boxes so player cannot go around it the enemies like the Space Invaders will slowly come down after few sec and more will spawn as they come down. After few sec randomly selected enemies will shoot a bullet straight.
The player wins when they reach 100 score and lose if touch the enemy or get hit by its bullet. 
The enemy keep increasing and pushing forward.

After score 50 strong enemies start to appear which takes 2 hit to die.


Singelton-
For singelton i made a game instance called BP_GI which helps us control all the score and ui elements that we may require in another scenes and in another elements like for observers.
This helped me control what values over to different scene easily and let all the actors like player and ui use it without being dependent on each other.
<img width="210" height="190" alt="image" src="https://github.com/user-attachments/assets/97c12c03-dd78-4ecd-b288-a97e91bf011c" />
<img width="913" height="518" alt="image" src="https://github.com/user-attachments/assets/9fd851e3-27d8-4bdb-b5a9-5331a1646544" />
<img width="871" height="476" alt="image" src="https://github.com/user-attachments/assets/7a6ed4f2-5582-43ac-a761-0707c3584ed5" />



Factory - 
For factory i am doing factory for the enemies sadly i didnt have time to make it wave based so it is just enemies based the game manager calls the factory and they spawn the enmies which are then stored in the game manager i didnt want to use object pooling for enemies cause they keep inc ther eis no specific amount for them.
The game amnager has a array of 2 different set of factory for string enemies and weak enemies. strong starts spawning when the score reaches above 50.

<img width="605" height="203" alt="image" src="https://github.com/user-attachments/assets/e3c70f9f-8351-4298-8989-2dcc06e8d624" />
<img width="332" height="173" alt="image" src="https://github.com/user-attachments/assets/b4b508c7-1707-4fe2-a7a1-12bce51638e8" />
<img width="309" height="182" alt="image" src="https://github.com/user-attachments/assets/cdaaa4ef-c24d-4718-94ea-eabb38efc2db" />

Observer - For observer i am doing event dispatcher for the score so that whenever a enemy is defeated we do add score and that sends a dispatcher when is being binded in the ui to update the score whenever the dispatch happenes. Before leaving the scene it unbinds itself.

<img width="725" height="302" alt="image" src="https://github.com/user-attachments/assets/f939fc0d-55f0-4167-80f5-21921ad65517" />
<img width="943" height="534" alt="image" src="https://github.com/user-attachments/assets/311c92ad-7fa4-416c-a39d-7f73243b1ec3" />

Polling is also being used for the highscore and timer it is directly linked to the variables in the game instance.

For the state i was not able to make enums cause of time but for now i have 2 state where player has ammo and can shoot and when player runs out he has to wait 1 sec for the ammo to get reset and start firing again. so survival and attack state.
<img width="577" height="470" alt="image" src="https://github.com/user-attachments/assets/c28876fc-7424-4ae0-be22-8dee0a7eab78" />
Enemies also has  state when they die for few sec they stop change color and act like they are going up in the sky. so they have attacking while pushing forward and dying.

For dirty flab i am using it many places here is one example
<img width="664" height="224" alt="image" src="https://github.com/user-attachments/assets/f20b501a-90d4-4cfe-a330-ef39f9e2beac" />

Whenever a bullet if fired so that it does not have to check 2 collisions over and over again i made a variable which lets it only check with player if its a enemy bullet and only for enemy if its a player bullet.

For object pooling i am doing that on the bullet for ht enemu and the player - 
In starting i inititaliz 20 bulelts for player and deacrtiviate it and for enemy i make 10 and deactiviate it for player i activate them and reuse them when shooting and for enemy i activiate randomly and use them for the enemy.
<img width="584" height="347" alt="image" src="https://github.com/user-attachments/assets/edd68972-48f1-447f-8108-dab5cb391454" />
<img width="584" height="233" alt="image" src="https://github.com/user-attachments/assets/2af39624-3d88-4c38-8d49-f4302c9b76fa" />
<img width="1269" height="544" alt="image" src="https://github.com/user-attachments/assets/bedad657-3bc1-47e3-8c66-24bd2ee2fa0b" />

in the image yopu can see 30 bullets in the scene but only one activated.
<img width="914" height="214" alt="image" src="https://github.com/user-attachments/assets/dab324d7-fe1c-4974-a833-c13877416697" />
<img width="729" height="129" alt="image" src="https://github.com/user-attachments/assets/eeb421c2-74d6-4a4d-897e-26ab2e024157" />
whenevr they collide with anything they deactivate instead of being deleted.

For the plugin i used a outside plugin called PCG  to help me make the enviourment fast in like 2 mins - 
<img width="1280" height="644" alt="Screenshot 2026-12-18 174551" src="https://github.com/user-attachments/assets/a2a962a4-6390-415f-8342-361e016e3e35" />

It helped me draw the surrondings using a spline without having to place it manually 








For the dirty flag when 



