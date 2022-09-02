This is the Sample State
``` javascript
{
    entities: {
        session: {
            current_user: {
                id: 1,
                username: sharkshark,
                email: shark@gym.com
            }
        }
        product: {
            1: {
                id: 1,
                name: 'crest hoodie',
                desc: 'lightweight and versatile workout hoodie',
                price: '45.00'
            }
            2: {
                id: 2,
                name: 'crest joggers',
                desc: 'comfortable and athletic workout pants',
                price: '35.00'
            }
        }
        review: {
            1:{
                id: 1,
                review: 'this is a comfortable hoodie',
                user_id: 1,
                product_id: 1
            }
        }
        cartItem: {
            1:{
                id: 1,
                session_id: 1,
                product_id: 1,
                quantity: 2
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
      },
    errors: {
        userErrors: ["Incorrect Username or Password"]
        paymentErrors: ["Missing/Incorrect field(s) in form"]
        reviewErrors: ["Missing field(s) in form"]
    }
}
```