# Doomsday

A small story about a big movie night.

I'm Srabon. This is a little thing I built for myself and six friends.

In December 2026, *Avengers: Doomsday* was about to open here. Seven of us wanted
to see it together. If you've ever chased tickets for a film like this, you know
the feeling: seats go live at some random hour, everyone refreshes at once, the
site crawls, and by the time the page finally loads the good rows are gone.

I didn't want to fight the crowd. I wanted to already be there when the doors
opened.

So I spent a day building this. It watches the ticket page quietly, from a few
places at once, and the second a show appears it moves: it picks seven seats
together in the middle rows, holds them, walks the booking all the way to the
payment step, and pings my phone with everything I need to finish paying before
the hold expires.

A few things I learned the honest way:

- The first version "booked" seven seats and actually locked three. The page
  happily carried on with a third of the order. I learned to count every lock
  and start over if one is missing.
- A seat map is a drawing, not a row. Two seats can have neighbouring numbers
  and still be on opposite sides of a walkway, so I pick by geometry now.
- On opening night the tiny premium halls empty first. These days I go for the
  big hall in the evening and take the middle block.

Most of what I make is small like this: something annoying happens, I write
something so it stops happening. This one just happens to involve a movie I
really wanted to see.

It worked. The seven of us got our row.

So that something built for a fun night doesn't get turned into an exploit,
the working code stays in a private repo. What's left here is just the story.

© 2026 Srabon. All rights reserved.
