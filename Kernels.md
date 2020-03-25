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
(**TODO**) qr_update_PRECISION(...) @ linsolve_generic.c ---> do this last! (avoid bottleneck..)  

Smoother ---> finest :

(**DONE**) block_d_plus_clover_PRECISION(...) @ dirac_generic.c  
(**DONE**) block_PRECISION_boundary_op(...) @ schwarz_generic.c  
(**DONE**) n_block_PRECISION_boundary_op(...) @ schwarz_generic.c  
(**DONE**) block_diag_oo_inv_PRECISION(...) @ oddeven_generic.c  
(**DONE**) block_n_hopping_term_PRECISION(...) @ oddeven_generic.c  
(**DONE**) block_diag_ee_PRECISION(...) @ oddeven_generic.c  
(**DONE**) block_hopping_term_PRECISION(...) @ oddeven_generic.c  

* * * *

FGMRES ---> coarser :

(**TODO**) coarse_diag_oo_inv_PRECISION(...) @ coarse_oddeven_generic.c  

Smoother ---> coarser :

(**TODO**) coarse_self_couplings_PRECISION(...) @ coarse_operator_generic.c  
(**TODO**) coarse_hopp_PRECISION(...) @ coarse_operator_generic.h  
(**TODO**) coarse_daggered_hopp_PRECISION(...) @ coarse_operator_generic.h  
(**TODO**) coarse_n_hopp_PRECISION(...) @ coarse_operator_generic.h  
(**TODO**) coarse_n_daggered_hopp_PRECISION(...) @ coarse_operator_generic.h  

* * * *

FGMRES ---> coarsest :

Nothing.

Smoother ---> coarsest :

Nothing.

---------------------------------------

OTHERS:

(**TODO**) solve_driver(...) @ top_level.c  
(**TODO**) rhs_define(...) @ top_level.c

---------------------------------------

In numbers:

-- total nr of Kernels:     19 (solver) + 2 (others) = 21  
-- nr of completed Kernels: 6  
-- fraction completed:      28.57%  