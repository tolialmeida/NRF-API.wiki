# AES ECB

Nrf51 use AES ECB 128 bit;
uint32_t sd_ecb_block_encrypt	(nrf_ecb_hal_data_t * 	p_ecb_data)	
                                   |    
                                   |------> is a struct: soc_ecb_key_t  	key (16 bytes)
 
                                                         soc_ecb_cleartext_t 	cleartext (16 bytes)
 
                                                         soc_ecb_ciphertext_t 	ciphertext (16 bytes)
 
