Main sections:

 - FGMRES (three types)
 - restriction (one type)
 - prolongation (one type)
 - smoother (three types)

---------------------------------------

FGMRES ---> finest :

(**TODO**) d_plus_clover_PRECISION(...) @ dirac_generic.c  
(**TODO**) global_norm_PRECISION(...) @ linalg_generic.c  
(**TODO**) trans_PRECISION(...) @ schwarz_generic.c  
(**TODO**) process_multi_inner_product_MP(...) @ linalg.c  
(**TODO**) global_norm_MP(...) @ linalg.c  

Smoother ---> finest :

(**DONE**) block_d_plus_clover_PRECISION(...) @ dirac_generic.c  

* * * *

FGMRES ---> coarser :

TODO.

Smoother ---> coarser :

TODO.

* * * *

FGMRES ---> coarsest :

TODO.

Smoother ---> coarsest :

TODO.

---------------------------------------

OTHERS:

(**TODO**) solve_driver(...) @ top_level.c  
(**TODO**) rhs_define(...) @ top_level.c