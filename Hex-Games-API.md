=Game API=

==Create Game==
{| border=1
|-
! Request
! Response
|-
|
<pre>
{
  event: 'create_game',
  name: 'Name'
}
</pre>
|
<pre>
{
  event: 'game_created',
  name: 'Name',
  id: 123456,
  player: 1
}
</pre>
|}


==Get Game==
{| border=1
|-
! Request
! Response
|-
|
<pre>
{
  event: 'get_game_info',
  id: 123456
}
</pre>
|
<pre>
{
  event: 'game_info',
  name: 'Name',
  id: 123456,
  player: 1
}
</pre>
|}

=Board API=
==Query Board==
{| border=1
|-
! Request
! Response
|-
| valign=top |
<pre>
{
  event: 'get_board_info',
  id: 123456
}
</pre>
|
<pre>
{
  event: 'board_def',
  radius: 10
}
</pre>

OR

<pre>
{
  event: 'board_def_full',
  cells: [
    {r:0, c: 0},
    {r:-1, c: 1},
    {r:1, c: 1},
  ]
}
</pre>

OR
<pre>
{
  event: 'remove_cells',
  cells: [
    {r:5, c: 5},
    {r:4, c: 4}
  ]
}
</pre>
|}

==Get Player Map==
{| border=1
|-
! Request
! Response
|-
| valign=top |
<pre>
{
  event: 'get_piece_map',
  id: 123456
}
</pre>
|
<pre>
{
  event: 'piece_map',
  replace: true,
  cells: [
    {r:0, c: 0, id: 'piece1', type: 'rook', color: 'black', player: 0},
    {r:-1, c: 1, id: 'piece2', type: 'night', color: 'black', player: 0},
    {r:2, c: 3, id: 'piece3', type: 'rook', color: 'white', player: 1},
    {r:3, c: 3, id: 'piece4', type: 'night', color: 'white', player: 1},
  ]
}
</pre>
|}


==Get Piece Moves==
{| border=1
|-
! Request
! Response
|-
| valign=top |
<pre>
{
  event: 'get_piece_moves',
  id: 123456,
  r: 1,
  c: 1
}
</pre>
|
<pre>
{
  event: 'piece_possible_moves',
  enabled: true,
  cells: [
    {r:-1, c: -1},
    {r:-1, c: 1},
    {r:0, c: 0},
    {r:0, c: 1},
  ]
}
</pre>
|}

==Move Piece==
{| border=1
|-
! Request
! Response
|-
| valign=top |
<pre>
{
  event: 'move_piece',
  id: 123456,
  from: {
    r: 1,
    c: 1
  },
  to: {
    r: 0,
    c: 0
  }
}
</pre>
|
<pre>
{
  event: 'piece_map',
  update: true,
  ... see above
}
</pre>
|}
