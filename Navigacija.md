
Možete pogledati ovaj kratak video da dobijete ideju o Navigation Componentu: https://www.youtube.com/watch?v=Y0Cs2MQxyIs

Napravila sam cijeli kostur aplikacije što se tiče navigacije: 
* napravila sam sve activityje i fragmente (prazne)
* nav graph
* u svakoj klasi sam napravila metode koje možemo pozivati na neki onClick, kad želimo navigirati na neki drugi ekran (znači umjesto onih Intenta)

## Nav graph
* strelice su _actions_, koriste se za migriranje između fragmenata
* svaki _destination_ (fragment) može imati _arguments_ (SafeArgs) - argumente koje ta destinacija očekuje, npr. ono proslijeđivanje objekta User
   * argumenti se mogu dodati u navigation xml-u
* primjer navigacije:

```java 
NavDirections action = WelcomeFragmentDirections.actionWelcomeFragmentToRegistrationFragment();
Navigation.findNavController(view).navigate(action); 
```

   * Action još u zagradi može imati argumente koji se proslijeđuju

* ova dva argumenta se dodaju u _action_ ako se neki _destination_ želi izbrisati iz backstacka nakon te akcije:

```java 
app:popUpTo="@id/navigation_prelogin"
app:popUpToInclusive="true"
 ```



## Struktura
Postoje samo dva activityja koji se ponašaju kao hostovi za fragmente:
* MainActivity - sadrži sve fragmente koji se pojavljuju prije logina/registracije (WelcomeFragment, LoginFragment, RegistrationFragment, AboutYouFragment)
   * nav graph: navigation_prelogin
* HomeActivity - sadrži sve fragmente koji se pojavljuju nakon što se korisnik ulogira (MyProfileFragment, SwipeFragment, ChatFragment, MessageFragment)
   * nav graph: navigation_postlogin

### Analogija:
| Tindroom             | Casa Nostra                                               |
|----------------------|-----------------------------------------------------------|
| SplashFragment       | -                                                         |
| WelcomeFragment      | MainActivity                                              |
| LoginFragment        | Login                                                     |
| RegistrationFragment | Register                                                  |
| AboutYouFragment     | AboutYou                                                  |
| RoomateFormFragment  | FindApartmentRoomate + OnlyRoomate + ApartmentAndRoomate  |
| MyProfileFragment    | MyProfileFragment                                         |
| SwipeFragment        | SwipeFragment                                             |
| MatchFragment        | ChatFragment                                              |
| ChatFragment         | MessagesFragment                                          |

## Fragment
Tu ću vam pisati neke razlike koje se sjetim u odnosu na activityje (s obzirom da sve što smo prije radile u activityjima, sad radimo u fragmentima)
* Viewovi i listeneri se inicijaliziraju u `onViewCreated()`(u activityju je to bilo u `onCreate()`).
* Context se dohvaća pomoću `getActivity()` (znači ono što je prije bilo `this.`... sad je `getActivity().`...)
* Inicijalizacija viewova: `getView().findViewById(R.id.view)` (u activityju je bez `getView()`)