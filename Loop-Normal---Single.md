`<?php while ( have_posts() ) : the_post(); ?> `
     `<?php the_title(); ?>`
     `<?php the_content(); ?>`
     `<?php the_post_thumbnail('thumbnail', array('class'=>'w100')); ?> 		`
`<?php endwhile; ?>`