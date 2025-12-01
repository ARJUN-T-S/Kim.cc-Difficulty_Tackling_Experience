# Kim.cc-Difficulty_Tackling_Experience

1)When we first tried using Firebase Authentication in React Native, we ran into multiple native-level issues — especially with Android build failures, Gradle version conflicts, and the need to configure Google Services JSON properly.

2)The Firebase SDK required additional native modules and linking, which kept breaking our build every time we installed a new package or updated dependencies.2

3)These native code requirements slowed us down heavily, and with hackathon time running out, fixing these errors wasn’t practical.

4)So I decided to switch to OAuth-based authentication because it avoided most of the native setup and worked smoothly with our backend using simple REST calls.

5)OAuth integration let us bypass the Gradle and native linking problems entirely and gave us a clean and reliable login flow.

6)With the authentication hurdle cleared, we could focus on implementing key Neighborly features like posts, offers, and service requests without worrying about build failures.

7)This smart shift saved us crucial time and stability, and it played a major role in helping us deliver a polished app and ultimately win the hackathon.
