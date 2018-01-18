	
	CONSTANTS
	---------
	MaxClients - max clients that can connect
	MaxChannels - max number of message channels
	KeyBytes - size of encryption key
	ConnectTokenBytes - size of connect token data
	SerializeCheckValue - value for serialize checks
	ConservativeMessageHeaderBits - bits per message header
	ConservativeFragmentHeaderBits - bits per fragment header
	ConservativeChannelHeaderBits - bits per channel header
	ConservativePacketHeaderBits - bits per packet header
	ChannelType - reliable, ordered OR unreliable, unordered
	MaxAddressLength - max length of address when converted to a string.
	
	STRUCTS
	-------
	ChannelConfig - properties for message channel.
	ConnectionConfig - properties for connections.
	ClientServerConfig - properties for clients and servers.
	ChannelPacketData - 	
	NetworkInfo - Network information for a connection.
	
	ENUMS
	-----
	AllocatorErrorLevel - No error OR Out of memory
	AddressType - IPV4 or IPV6
	MessageFactoryErrorLevel - non or failed to allocate
	ChannelCounters - sent, received, num counters
	ChannelErrorLevel - none, desync, send queue full, blocks disabled, failed to serialize, out of memory
	ClientState - 
	
	DEFINES
	-------
	YOJIMBO_LOG_LEVEL_NONE
	YOJIMBO_LOG_LEVEL_ERROR
	YOJIMBO_LOG_LEVEL_INFO
	YOJIMBO_LOG_LEVEL_DEBUG
	
	MACROS
	------
	YOJIMBO_NEW() - Macro for creating new object instance
	YOJIMBO_DELETE() - Macro for deleting an object created with YOJIMBO_NEW()
	YOJIMBO_ALLOCATE() - Macro for allocating a block of memory with yojimbo allocator.
	YOJIMBO_FREE() - Macro for freeing block of memory with yojimbo allocator.
	serialize_int - helper macro for unified serialize functions
	serialize_bits - helper macro for unified serialize functions
	serialize_bool - helper macro for ""
	serialize_float_internal - ""
	serialize_float ""
	serialize_uint32 ""
	serialize_uint64 ""
	serialize_double_internal ""
	serialize_double ""
	serialize_bytes_internal ""
	serialize_bytes ""
	serialize_string_internal ""
	serialize_string ""
	serialize_align ""
	serialize_check ""
	serialize_object ""
	serialize_address_internal ""
	serialize_address 
	serialize_int_relative_internal ""
	serialize_int_relative ""
	serialize_ack_relative_internal 
	serialize_ack_relative
	serialize_sequence_relative_internal
	serialize_sequence_relative
	read_bits
	read_int
	read_bool
	read_float
	read_uint32
	read_uint64
	read_double
	read_bytes
	read_string
	read_align
	read_check
	read_object
	read_address
	read_int_relative
	read_ack_relative
	read_sequence_relative
	write_bits
	write_int
	write_float
	write_uint32
	write_uint64
	write_double
	write_bytes
	write_string
	write_align
	write_check
	write_object
	write_address
	write_int_relative
	write_ack_relative
	write_sequence_relative
	YOJIMBO_VIRTUAL_SERIALIZE_FUNCTIONS()
	YOJIMBO_MESSAGE_FACTORY_START()
	YOJIMBO_DECLARE_MESSAGE_TYPE()
	YOJIMBO_MESSAGE_FACTORY_FINISH()
	
	
	FUNCTIONS
	---------
	InitializeYojimbo() - Call this before anything else.
	ShutdownYojimbo() - Call this when you're done.
	yojimbo_min() - get min of two values
	yojimbo_max() - get max of two values
	yojimbo_clamp() - clamps a value between a min and max
	yojimbo_swap() - swaps two values
	yojimbo_abs() - gets absolute value
	yojimbo_sleep() - sleep for a number of seconds
	yojimbo_time() - Gets high res time as double
	yojimbo_log_level() - Sets log level.
	yojimbo_printf - used to print logs
	(*yojimbo_assert_function)() - define an assert function
	yojimbo_set_printf_function() - sets yojimbo_printf()
	yojimbo_set_assert_function() - sets assert function.
	GetAllocatorErrorString() - Convert allocator error to string.
	random_bytes() - crypto secure random data
	random_int() - generate random int between two numbers
	random_float() - generate random float between two numbers
	PopCount() - Calculates the number of bits flipped in 1 in an integer
	Log2() - Calculates the log2 of u32
	BitsRequired() - Calculates the number of bits required to serialize an integer value.
	popcount() - Calculates the population count of an unsigned 32 bit integer.
	log2() - Calculates log2 of u32
	bits_required() - See BitsRequired
	bswap(u64) - Reverse the order of bytes in 64 bit int.
	bswap(u32) - Reverse the order of bytes in 32 bit int.
	bswap(u16) - Reverse the order of bytes in 16 bit int.
	host_to_network() - convert from local byte order to network byte order.
	network_to_host() - convert from network byte order to local 
	sequence_greater_than() - compares 16 bit sequence numbers and accomodates int rollover to zero
	sequence_less_than() - opposite of sequence_greater_than()
	signed_to_unsigned() - converted signed to unsigned using zigzag encoding.
	unsigned_to_signed() - opposite of signed_to_unsigned()
	murmur_hash_64() - 64 bit murmur hash.
	base64_encode_string() - base 64 encode a string.
	base64_decode_string() - base 64 decode string.
	base64_encode_data - base 64 encode block of data.
	base64_decode_data - base 64 decode block of data.
	print_bytes() - print bytes with a label (useful for packet printing)
	GetChannelErrorString() - convert channel error to string
	
	CLASSES
	-------
	Allocator::Allocator - A memory allocator.
	Allocator::Allocate - Allocates memory.
	Allocator::Free - Frees memory.
	Allocator::GetErrorLevel - Get error.
	Allocator::ClearError - Clear all errors.
	
	DefaultAllocator::Allocator - Default allocator.
	
	TLSFAllocator::Allocator - TLSF Allocator.
	
	BitArray::BitArray - Simple bit array.
	BitArray::Clear - clears all bits to zero.
	BitArray::SetBit - set a bit to 1
	BitArray::ClearBit - set a bit to 0
	BitArray::GetBit - Get the value of a bit
	BitArray::GetSize - Gets the size of the bit array (in num of bits)
	
	Queue::Queue - A simple templated queue.
	Queue::Clear - Clear all entires in the queue
	Queue::Pop - Pop a value off the queue.
	Queue::Push - Push a value on the queue.
	Queue::[] - Random access for entries in the queue.
	Queue::[] - a Const version of the above.
	Queue::GetSize - Gets the size of the queue.
	Queue::IsFull - Is the queue full? 
	Queue::IsEmpty - Is the queue empty?
	Queue::GetNumEntries - Get the number of entries in queue.
	
	SequenceBuffer::SequenceBuffer - Structure that stores data indexed by a sequence number.
	SequenceBuffer::Reset - Resets the buffer.
	SequenceBuffer::Insert - Insert an entry in the buffer
	SequenceBuffer::Remove - Removes an entry from the buffer
	SequenceBuffer::Available - Is the entry at a given sequence number currently unoccupied?
	SequenceBuffer::Exists - Does the entry exist?
	SequenceBuffer::Find - Get the entry corresponding to a sequence number.
	SequenceBuffer::Find - const version of the above.
	SequenceBuffer::GetAtIndex - Gets entry at specified index.
	SequenceBuffer::GetAtIndex - const version of the above.
	SequenceBuffer::GetSequence - Get the most recent sequence added to buffer.
	SequenceBuffer::GetIndex - Get the entry index for a sequence number.
	SequenceBuffer::GetSize - Get the size of the buffer.
	
	BitWriter::BitWriter - Bitpacks uints to a buffer.
	BitWriter::WriteBits - Write bits to the buffer.
	BitWriter::WriteAlign - Write an alignment to the bit stream, padding zeroes so the bit index becomes a multiple of 8
	BitWriter::WriteBytes - Write an array of bytes to the stream.
	BitWriter::FlushBits - Flush any remaining bits to memory. (call this after you've finished writing bits to flush the last dword of scratch to memory!)
	BitWriter::GetAlignBits - How many align bits would be written if we were to write an align right now?
	BitWriter::GetBitsWritten - How many bits have we written so far?
	BitWriter::GetBitsAvailable - How many bits are still available to write?
	BitWriter::GetData - Get a pointer to the data written by the bit writer.
	BitWriter::GetBytesWritten - the number of bytes flushed to memory.
	
	BitReader::BitReader - Reads bit packed ints from a buffer.
	BitReader::WouldReadPastEnd - Would it read past the buffer?
	BitReader::ReadBits - Read bits from the bit buffer.
	BitReader::ReadAlign - Call this on read to correspond to a WriteAlign call when the buffer was written using a BitWriter
	BitReader::ReadBytes - Read bytes from the bitpacked data.
	BitReader::GetAlignBits - How many align bit would be read if we were to read an align right now?
	BitReader::GetBitsRead - How many bits have we read so far?
	BitReader::GetBitsRemaining - How many bits are still available to read?
	
	BaseStream::BaseStream - Functionality common to all stream classes
	BaseStream::SetContext - Set a context on a stream. Contexts are used to supply data thaat is needed to read and write packets.
	BaseStream::GetContext - Get the context.
	BaseStream::GetAllocator - Get the allocator set on the stream.
	
	WriteStream::BaseStream - Stream class for writing bitpacked data.
	WriteStream::SerializeInteger - Serialize (write) an int.
	WriteStream::SerializeBits - Serialize a number of bits.
	WriteStream::SerializeBytes - Serialize a number of bytes.
	WriteStream::SerializeAlign - Serialize an align.
	WriteStream::GetAlignBits - If we were to write an align, how many bits would be rqeuired?
	WriteStream::SerializeCheck - Serialize a safety check to the stream.
	WriteStream::Flush - Flush the stream to memory after you finish writing.
	WriteStream::GetData - Get a pointer to the data written by the stream.
	WriteStream::GetBytesProcessed - How many bytes have been written so far?
	WriteStream::GetBitsProcessed - Get number of bits written so far.
	
	ReadStream::BaseStream - Stream class for reading bitpacked data.
	ReadStream::SerializeInteger - Serialize (read) an int.
	ReadStream::SerializeBits - Serialize a number of bits.
	ReadStream::SerializeBytes - Serialize a number of bytes.
	ReadStream::SerializeAlign - Serialize an align.
	ReadStream::GetAlignBits - If we were to read an align right now, how many bits would we need to read?
	ReadStream::SerializeCheck - Serialize a safety check from the stream.
	ReadStream::GetBitsProcessed - Get number of bits read.
	ReadStream::GetBytesProcessed - Get number of bytes read.
	
	MeasureStream::BaseStream - Stream class for estimating how many bits it would take to serialize something.
	MeasureStream::SerializeInteger - Serialize (measure) an int.
	MeasureStream::SerializeBits - Serialize a number of bits.
	MeasureStream::SerializeBytes - Serialize a number of bytes.
	MeasureStream::SerializeAlign - Serialize an align.
	MeasureStream::GetAlignBits - If we were to read an align right now, how many bits would we need to read?
	MeasureStream::SerializeCheck - Serialize a safety check from the stream.
	MeasureStream::GetBitsProcessed - Get number of bits read.
	MeasureStream::GetBytesProcessed - Get number of bytes read.
	
	Address::Address - An IP Address and port number.
	Address::Clear - Clears the address.
	Address::GetAddress4 - Get the IPv4 address data.
	Address::GetAddress6 - Get the IPv6 address data.
	Address::SetPort - Set the port number.
	Address::GetPort - Get the port number.
	Address::GetType - Return Address Type enum
	Address::ToString - Convert address to string.
	Address::IsValid - True if the address is valid.
	Address::IsLoopback - True if it's a loopback address.
	Address::IsLinkLocal - Is this an IPv6 link local address
	Address::IsSiteLocal - Is this an IPv6 site local address
	Address::IsMulticast - Is this a IPv6 multicast address.
	Address::IsGlobalUnicast - Is this an IPv6 global unicast address.
	Address::==
	Address::!=
	
	Serializable::Serializable - Interface for an object that knows how to read, write and measure how many bits it would take up in a bit stream.
	Serializable::ReadStream - virtual serialize read function.
	Serializable::WriteStream - virtual serialize write function.
	Serializable::MeasureStream - virtual serialize measure function.
	
	Message::Serializable - Object that can be serialized to a bitstream and carried inside a ConnectionPacket.
	Message::SetId - Set the message ID
	Message::GetId - Get message ID
	Message::GetType - Get message type
	Message::GetRefCount - get reference count on the message.
	Message::IsBlockMessage - Is this a block message?
	Message::SerializeInternal(read) - virtual serialize read function.
	Message::SerializeInternal(write) - virtual serialize write function
	Message::SerializeInternal(measure) - virtual serialize measure function\
	
	BlockMessage::Message - A message which can have a block of data attached to it.
	BlockMessage::AttachBlock - attach a block to this message.
	BlockMessage::DetackBlock - detach a block from this message. You are responsible for copying block pointer and allocator and make sure the block is freed.
	BlockMessage::GetAllocator - get the allocator used to allocate the block.
	BlockMessage::GetBlockData - Get the block data pointer.
	BlockMessage::GetBlockData(const version) - Get a constant pointer to a block of data.
	BlockMessage::GetBlockSize - Get the size of the block attached to this message.
	
	MessageFactory::MessageFactory - Message factory allocator.
	MessageFactory::CreateMessage - Create a message by type.
	MessageFactory::AcquireMessage - Add a reference to a message.
	MessageFactory::ReleaseMessage - Remove a reference from a message.
	MessageFactory::GetNumTypes - Get the number of message types supported by this factory.
	MessageFactory::GetAllocator - Get the allocator used to create messages.
	MessageFactory::GetErrorLevel - Get the error level.
	MessageFactory::ClearErrorLevel - clear the error level back to no error.
	
	Channel::Channel - common functionality across channel types.
	Channel::Reset - reset the channel
	Channel::CanSendMessage - true if message can be sent over channel
	Channel::SendMessage - queue a message to be sent across this channel
	Channel::ReceiveMessage - Pops the next message off the receive queue if one is available.
	Channel::AdvanceTime - Advance channel time.
	Channel::GetPacketData - Get channel packet data for this channel.
	Channel::ProcessPacketData - Process the packet data included in this connection packet.
	Channel::ProcessAck - Process a connection packet ack.
	Channel::GetErrorLevel - Get the channel error level.
	Channel::GetChannelIndex - Gets the channel index.
	Channel::GetCounter - Get a counter value.
	Channel::ResetCounters - Resets all counter values to zero.
	
	ReliableOrderedChannel::Channel - message sent across this channel are guaranteed to arrive in the order they were sent.
    ReliableOrderedChannel::HasMessageToSend - Are there any unacked message in the send queue?
	ReliableOrderedChannel::GetMessagesToSend - Get messages to include in a packet
	ReliableOrderedChannel::GetMessagePacketData - Fill channel packet data with messages.
	ReliableOrderedChannel::AddMessagePacketEntry - Add a packet entry for the set of message included in a packet.
	ReliableOrderedChannel::ProcessPacketMessages - Process messages included in a packet.
	ReliableOrderedChannel::UpdateOldestUnackedMessageId - Track the oldest unacked message id in the send queue.
	ReliableOrderedChannel::SendingBlockMessage - True if we are currently sending a block message.
	ReliableOrderedChannel::GetFragmentToSend - Get the next block fragment to send.
	ReliableOrderedChannel::GetFragmentPacketData - Fill the packet data with block and fragment data.
	ReliableOrderedChannel::AddFragmentPacketEntry - Adds a packet entry for the fragment.
	ReliableOrderedChannel::ProcessPacketFragment - Process a packet fragment.
	
	UnreliableUnorderedChannel::Channel - Messages sent across this channel are not guaranteed to arrive and may be received in a different order than they were sent.
	
	Connection::Connection - Sends and receives messages across a set of user defined channels.
	Connection::Reset - 
	Connection::CanSendMessage - 
	Connection::SendMessage -
	Connection::ReceiveMessage - 
	Connection::ReleaseMessage -
	Connection::GeneratePacket - 
	Connection::ProcessPacket - 
	Connection::ProcessAcks - 
	Connection::AdvanceTime -
	Connection::GetErrorLevel -
	
	NetworkSimulator::NetworkSimulator - Simulates packet loss, latency, jitter and duplicate packets.
	NetworkSimulator::SetLatency - Set the latency in milliseconds.
	NetworkSimulator::SetJitter - Set the packet jitter in milliseconds.
	NetworkSimulator::SetPacketLoss - Set the amount of packet loss to apply on send.
	NetworkSimulator::SetDuplicates - Set percentage change of packet duplicates.
	NetworkSimulator::IsActive - Is the network simulator active
	NetworkSimulator::SendPacket - Queue a packet to send.
	NetworkSimulator::ReceivePackets - Receive packets sent to any address.
	NetworkSimulator::DiscardPackets - Discard all packets in the network sim.
	NetworkSimulator::DiscardClientPackets - Discard packets sent to a particular client index.
	NetworkSimulator::AdvanceTime - Advance network simulator time.
	
	Adapter::Adapter - Specifies the message factory and callbacks for clients and servers.
	Adapter::CreateAllocator - Specify a custom allocator.
	Adapter::CreateMessageFactory - Override to create a message factory used by the client and server.
	Adapter::ClientSendLoopbackPacket - Override this callback to process packets sent from clietn to server over loopback.
	Adapter::ServerSendLoopbackPacket - Override to process packets sent from client to server over loopback.
	Adapter::OnServerClientConnected - Override to get a callback when a client connects to a server.
	Adapter::OnServerClientDisconnected - Override to get a callback when a client disconnects from the server.
	
	ServerInterface::ServerInterface - The server interface
	ServerInterface::SetContext - Set the context for reading and writing packets.
	ServerInterface::Start - Start the server and allocate client slots.
	ServerInterface::Stop - Stop the server and free client slots.
	ServerInterface::DisconnectClient - Disconnect the client at the specified index.
	ServerInterface::DisconnectAllClients - Disconnect all clients from the server.
	ServerInterface::SendPackets - Send packets to connected clients.
	ServerInterface::ReceivePackets - Receive packets from connected clients.
	ServerInterface::AdvanceTime - Advance server time.
	ServerInterface::IsRunning - Is the server running?
	ServerInterface::GetMaxClients - Get the max number of clients that can connect to the server.
	ServerInterface::IsClientConnected - is the client at this index connected?
	ServerInterface::GetClientId - Get the unique id of the client.
	ServerInterface::GetNumConnectedClients - Get the number of clients taht are connected.
	ServerInterface::GetTime - Gets the current server time.
	ServerInterface::CreateMessage - Create a message of the specified type for the specific client.
	ServerInterface::AllocateBlock - Helper function to allocate a data block.
	ServerInterface::AttachBlockToMessage - Attach data block to message.
	ServerInterface::FreeBlock - Free a block of memory.
	ServerInterface::CanSendMessage - Can we send a message to a particular client on a channel?
	ServerInterface::SendMessage - Send a message to a client over a channel
	ServerInterface::ReceiveMessage - Receieve a message from a client over a channel.
	ServerInterface::ReleaseMessage - Release a message.
	ServerInterface::GetNetworkInfo - Get client network info.
	ServerInterface::ConectLoopbackClient - Connect a loopback client.
	ServerInterface::DisconnectLoopbackClient - Disconnect a loopback client.
	ServerInterface::IsLoopbackClient - Is this client a loopback client?
	ServerInterface::ProcessLoopbackPacket - Process loopback packet.
	
	BaseServer::ServerInterface - Common functionality across server implementations.
	
	Server::BaseServer - Dedicated server implementation.
	
	ClientInterface::ClientInterface - The client interface
	ClientInterface::SetContext - Set the context for reading and writing packets
	ClientInterface::Disconnect - Disconnect from server.
	ClientInterface::SendPackets - Send packets to server.
	ClientInterface::ReceivePackets - Receive packets from server.
	ClientInterface::AdvanceTime - Advance client time.
	ClientInterface::IsConnecting - Is the client connecting to a server?
	ClientInterface::IsConnected - Is the client connected to the server?
	ClientInterface::IsDisconnected - Is the client disconnected?
	ClientInterface::ConnectionFailed - Is the client in an error state?
	ClientInterface::GetClientState - Get current client state
	ClientInterface::GetClientIndex - Get the client index.
	ClientInterface::GetClientId - Get the client id.
	ClientInterface::GetTIme - Get the current client time.
	ClientInterface::CreateMessage - Create a message of the specified type
	ClientInterface::AllocateBlock - Helper function to allocate a block of data
	ClientInterface::AttachBlockToMessage - Attach data block to message
	ClientInterface::FreeBlock - Free a block of memory.
	ClientInterface::CanSendMessage - Can we send a message on a channel?
	ClientInterface::SendMessage - Send a mesage on a channel.
	ClientInterface::ReceiveMessage - Receive a message from a channel
	ClientInterface::ReleaseMessage - Release a message
	ClientInterface::GetNetworkInfo - Get client network info
	ClientInterface::ConnectLoopback - Connect to server over loopback
	ClientInterface::DisconnectLoopback - Disconnect from server over loopback
	ClientInterface::IsLoopback - Is this a loopback client?
	ClientInterface::ProcessLoopbackPacket - Process Loopback packet
	
	BaseClient::ClientInterface
	
	Client::BaseClient
	
	Matcher::Matcher - Communicates with the matcher web server over HTTPS
	Matcher::Initialize - Initialize a matcher
	Matcher::RequestMatch - Request a match. This is how clients get connect tokens from matcher.go
	Matcher::GetMatchStatus - Get current match status.
	Matcher::GetConnectToken - Get connect token.
