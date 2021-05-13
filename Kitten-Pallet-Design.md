# Welcome to the excercise-1-and-2 wiki!

## # A solution for e.x 2 the kitty pallet:

- Types => The definition of the data structure used in the pallet
- Trait => Defines the associated type and dependencies // Everything we need from outside the pallet
- Storages => The definition of the on-chain storage
- Calls => Dispatchable calls - Methods a user can trigger by sending a transaction
- Errors => The errors that could be emmited
- Events => The events that could be emmited
- Module => The public api accessible by other pallets

- Types
  - struct Kitty
    - dna: Hash
    - name: string
    - owner: AccountId
- Trait
  - Event
- Storage
  - Kittens: map dna => Kitty
- Calls
  - fn mint_kitten
  - fn transfer_kitten
    - recipient: AccountId
- Events
  - KittenMinted
    - dna: Hash
  - KittenTransfered:
    - dna: Hash
- Error
  - KittenAlreadyExist:
    - dna: Hash
- Module
  - get_kittens
    - who: AccountId