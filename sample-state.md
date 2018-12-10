```js
{
   entities: {
       users: {
           2: {
            id: 2,
            username: 'Leslie',
            email: 'leslie@parks.com',
            image_url: 'www.image.img'
           },
           2: {
            id: 3,
            username: 'Andy',
            email: 'andy@parks.com',
            image_url: default: 'icon.jpg'
           }
       },
       bills: {
           1: {
            id: 1,
            title: 'pizza',
            category: 'food/drinks',
            balance: 18.00,
            settled: false,
            creator_id: 2
           },
           2: {
            id: 2,
            title: 'movie',
            category: 'activities',
            balance: 22.00,
            settled: false,
            creator_id: 3
           }
       },
       payments: {
           1: {
            id: 1,
            user_id: 3,
            bill_id: 1,
            amount: 9.00
           },
           2: {
            id: 2,
            user_id: 3,
            bill_id: 2,
            amount: 11.00
           }
       },
       friendships: {
           1: {
            id: 1,
            friend1_id: 3,
            friend2_id: 2
           }
       },
       comments: {
           1: {
            id: 1,
            user_id: 3,
            bill_id: 1,
            body: "great pineapple pizza Leslie!" 
           },
           2: {
            id: 2,
            user_id: 2,
            bill_id: 2,
            body: "such a good movie!"
           }
       }
   },
   ui: {
   },
   errors: {  
    login: ["Invalid Credentials"],
    billForm: ["Amount can not be blank"],   
   },
   session: { 
      currentUserId: 2
   }
}
```