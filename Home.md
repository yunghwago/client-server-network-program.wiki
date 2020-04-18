Welcome to the client-server-network-program wiki!

Client programs can connect to the server to play the game. 
Clients send their guess to the server. 

The server responds by sending the current game status back to the client.
The server will choose a new word at random for each client that connects, so different players
get different words and the same player will also get a different word if they connect to play
another time. (Well, technically there's a very tiny chance that the same word might get picked
again purely by random chance - that's okay.) 

A test file that contains a bunch of words acts as the word bank for the server to choose from. 
It is formatted with one word on each line.

The filename in this program is named: "words.txt"

The location of the file was hardcoded in to a specific directory, but shouldn't be too hard to change.

-------------------------------------------------------------------------------------------------------
Here is the process to play the game:
1. The player (client) is prompted to enter their name and the name is sent to the server.
2. A word is chosen at random for the player to guess. The number of letters in the word is
sent to the client.
3. The player may guess a letter.
4. The client sends the guess to the server.
5. The server checks if the word contains the guessed letter, and if so, at which positions in
the word the letter is found. (We want to find all matches, not just the first match.)
6. The server responds to the client with the result of the guess, which should include:
o whether the guess was correct or not
o how many guesses have been made so far (including this one - so the server will
return 1 after the first guess)
o A correct guess should also include all the index positions of where in the word
that letter was found. (Be sure to include all matches, so there may be more
than one index value to return...)
7. The server should also check if the game is won after each guess. The player wins when
they have guessed all the letters in the word. If the game is won, continue to step 8;
otherwise go back to step 3 and repeat.
8. When the game is won, the server will respond with a victory message that indicates the
number of turns it took to guess the word. (Don't forget to include the final guess as a
turn!)
9. In addition, the server will send a leader board indicating the name of the top three
players along with their scores (lower scores are better).
-------------------------------------------------------------------------------------------------------

Hangman Client
Here is a more detailed description of the client:
1. Start the client with two required command line arguments (in this order):
o Required arguments are:
 IP address of the server
 port of the server process (use one of the ports assigned to you - see
below)
o Print an error and exit if the necessary command line arguments are not
provided, or they are not valid
 e.g., giving "foo" for the port number would be invalid, since it is clearly
not a number
 Do not spend effort writing complicated code to check if numbers and IP
addresses are valid - there are functions available that will produce errors
if given invalid data (number of IP addresses), so all you need to do is
handle the errors returned from those functions.
2. Connect to the server. Exit with an appropriate error message if a connection could not
be established.
3. Ask the user for their name.
4. Send the name to the server.
5. Ask the user for a guess.
6. You may check the user input for validity if you want - but you still need to check it on
the server as well, even if you check it here, though! If the guess is invalid, print an error
message and go back to step 5.
7. Send the guess to the server.
8. Receive the guess response from the server.
9. If the guess was incorrect, print the number of guesses to the screen and go back to step
5. If the guess was a correct letter guess, the client should print the number of guesses
and display all letters the player has correctly guessed so far with some character (e.g., -
or _ ) to indicate spaces where the letter has not yet been guessed correctly. (For
example, if the word is "HELLO" and the player has previously guessed 'H', 'A', and just
guessed 'L', then you would print H_LL_ )
Note: The remaining steps are only carried out if the guess was successful.
10. If the player made a correct guess and it was the last letter needed, print the complete
word and number of guesses taken to the screen.
11. Receive leader board information from the server.
12. Print leader board information to the screen.
13. Close the connection with the server.
-------------------------------------------------------------------------------------------------------
Hangman Server
Here is a more detailed description of the multithreaded server:
1. Start the server which has one required command line argument:
o port number (use one of the ports assigned to you - see below)
2. Listen for a client. (You should listen on the provided port number and INADDR_ANY
address.)
3. When a client connects, create a new thread to process that client (see below).
4. The server will run forever until aborted (Ctrl-C).
The following steps correspond how to process each client:
1. Choose a word at random for the player (client) to guess.
o Note that each client that connects will get their own unique random word!
2. Print the word to the screen (printed on the server process' output; the client process
should never know what the word is until the player has guessed it correctly)
o Printing the word is important!! While this is not necessary for actual gameplay,
it helps both your debugging and my grading. :)
3. The first communication step is to receive the player's name from the client.
4. Then receive a guess of from the client. Check that the guess is valid!
5. If the guess was not the final guess for the word, send the result of the guess and go
back to step 4.
Note: The remaining steps are only carried out when the player has won.
6. Send the result of the final guess, as normal.
7. Update the leader board if the player made the top three.
8. Send the current leader board to the client.
o Note that the scores are floating point numbers - there are minor complications
sending binary floating-point numbers over the network. However, sending
strings is relatively easier. Feel free to send the entire leaderboard as one string
(possibly containing newline characters in the string, if necessary).
o The leaderboard should be displayed with scores to two decimal places
(although position in the leader board may be determined by the complete
floating-point values – so apparent ties may not really be ties).
9. Close the connection with the client.
-------------------------------------------------------------------------------------------------------
Leader Board
A few notes about the leader board:
- When the server is started, the leader board initially starts empty.
- If the leader board contains fewer than three entries, only display the current number of
entries.
- Ordering in the event of a tie is unspecified - i.e., either ordering option is okay. (Since
scores are floating point numbers, we expect exact ties to be extremely rare.)
- (This means you should probably consider handling ties in whichever way is
easiest / least complicated to code - don't make it more complicated than
necessary!)
- The output of the client should display each person on the leader board on its own line
with each line displaying the user name and the score (as shown in the example below.)
- Did you notice that the data structure storing the leader board is shared among the
different client threads? Your program should protect against any issues that may arise
from sharing the leader board.
-------------------------------------------------------------------------------------------------------
