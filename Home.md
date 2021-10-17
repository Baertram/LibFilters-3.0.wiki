# LibFilters
This library is used to filter inventory items (show/hide) at the different panels/inventories -> Libfilters uses the
term "filterType" for the different filter panels. Each filterType is represented by the help of a constant starting
with LF_<panelName> (e.g. LF_INVENTOR, LF_BANK_WITHDRAW), which is used to add filterFunctions of different addons
to this inventory. See table libFiltersFilterConstants for the value = "filterPanel name" constants.

The registered filterFunctions will run as the inventories are refreshed/updated, either by internal update routines as
the inventory's "dirty" flag was set to true. Or via function SafeUpdateList (see below), or via some other update/refresh/
ShouldAddItemToSlot function (sme of them are overwriting vanilla UI source code in the file helpers.lua).
LibFilters3 will use the inventory/fragment (normal hooks), or some special hooks (e.g. ENCHANTING -> OnModeUpdated) to
add the LF* constant to the inventory/fragment/variables.

The filterFunctions will be placed at the inventory.additionalFilter entry, and will enhance existing functions, so
that filter funtions sumarize (e.g. addon1 registers a "Only show stolen filter" and addon2 registers "only show level
10 items filter" -> Only level 10 stolen items will be shown then).

The function InstallHelpers below will call special code from the file "helper.lua". In this file you define the
variable(s) and function name(s) which LibFilters should "REPLACE" -> Means it will overwrite those functions to add
the call to the LibFilters internal filterFunctions (e.g. at SMITHING crafting tables, function
EnumerateInventorySlotsAndAddToScrollData -> ZOs vanilla UI code + usage of self.additionalFilter where Libfilters
added it's filterFunctions).


[Important]
You need to call LibFilters3:InitializeLibFilters() once in any of the addons that use LibFilters, to
create the hooks and init the library properly!